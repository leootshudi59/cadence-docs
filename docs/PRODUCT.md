# Contexte projet — Application de gestion de voyages

Je développe seul une web app de gestion de voyages, puis une app mobile.
Usage initial : moi + ma famille (~5 personnes). Ouverture publique envisagée
plus tard.

## Le concept

L'utilisateur crée un voyage (ville + dates) et obtient une page agrégeant
TOUTES ses réservations : transports, hébergements, restaurants, activités.
Chaque page voyage affiche un calendrier chronologique. La page personnelle
agrège les calendriers de tous les voyages.

Un voyage peut être partagé avec d'autres participants, qui le retrouvent
alors dans leur propre compte.

## Positionnement — ce qui me différencie de TripIt et Wanderlog

Ce n'est pas un carnet de voyage de plus. C'est un COPILOTE qui saisit les
réservations tout seul et VÉRIFIE en permanence que le voyage tient debout,
y compris au regard des contraintes humaines des voyageurs.

---

## Fonctionnalité 1 — Parsing LLM multilingue

Import automatique des réservations : l'utilisateur transfère ses emails de
confirmation à une adresse dédiée, ou uploade un PDF / une capture d'écran.
Un LLM extrait les données en sortie structurée validée par Zod.
Contrairement aux parsers historiques de TripIt (à base de templates), un LLM
fonctionne quelle que soit la langue et le format.

### Choix technique LLM
- Abstraction via **Vercel AI SDK** (`generateObject` + schéma Zod), modèle
  configurable par variable d'environnement — jamais d'appel en dur à un
  fournisseur.
- **OpenRouter en phase d'évaluation** pour benchmarker plusieurs modèles
  rapidement, puis appel direct au fournisseur retenu en production (moins
  d'intermédiaires sur des données personnelles).
- Modèle de classe « petit et rapide » suffisant : l'extraction structurée
  n'exige pas un modèle de raisonnement coûteux. Critères de sélection :
  sorties structurées natives, vision (PDF scannés / captures), multilingue
  réel, coût par appel, hébergement UE.
- Sélection par **benchmark sur un corpus de 30 emails réels** (SNCF, Air
  France, Booking, Airbnb, restaurants et musées étrangers) annotés à la main.
  Métrique : taux d'extraction correcte PAR CHAMP.

### Règles du pipeline que je m'impose
1. Stocker TOUJOURS le contenu brut ingéré (table `raw_ingestions`), afin de
   pouvoir rejouer l'extraction quand le schéma évoluera.
2. Ne jamais demander au LLM ce qu'il peut inventer : il extrait les codes IATA
   et les heures LOCALES SANS FUSEAU ; mon code résout ensuite fuseau, GPS,
   taux de change et durées.
3. Triage par score de confiance : >0.9 création auto, 0.6–0.9 créé + badge
   « à vérifier », <0.6 file de validation manuelle.
4. Déduplication sur le numéro de confirmation (UPDATE, pas INSERT).
5. Traitement asynchrone (queue), jamais dans la requête HTTP.
6. Un email est une entrée non fiable : la sortie du LLM ne déclenche jamais
   d'action, elle remplit uniquement des données validées par Zod.

---

## Fonctionnalité 2 — Moteur de règles unifié (LE CŒUR DU PRODUIT)

Une fonction pure et déterministe `evaluateTrip(ctx): Violation[]`, vivant dans
`packages/shared` pour tourner à l'identique sur web, mobile et cron serveur.
AUCUN LLM ici : le moteur doit être testable et explicable.

```typescript
type Violation = {
  ruleId: string;
  severity: 'blocking' | 'warning' | 'info';
  message: string;
  affectedTravelers: string[];
  relatedBookingIds: string[];
  suggestion?: string;
};
```

J'ai rédigé un catalogue d'environ 50 règles réparties en 8 familles :
- **A. Complétude** — aller/retour manquant, nuit sans hébergement, transfert
  absent, réservation orpheline
- **B. Temporalité** — correspondance trop courte, chevauchement, transit
  impossible, bagages en suspens, activité trop tardive avant l'enregistrement,
  changement d'heure pendant le séjour
- **C. Documents & formalités** — passeport expirant à moins de 6 mois du
  retour, visa manquant ou expirant, autorisation de sortie du territoire pour
  un mineur, permis international, vaccins, CEAM
- **D. Mobilité & rythme** — dépassement de la limite de marche, lieu non
  accessible PMR, escaliers, départ trop matinal, absence de pause, journée
  surchargée, conflit avec la sieste d'un enfant
- **E. Alimentation & santé** — régime non couvert par un restaurant réservé,
  risque allergique, aucun créneau repas, réserve de traitement insuffisante
- **F. Contexte du lieu** — lieu fermé ce jour-là, hors horaires, fermeture
  saisonnière, réservation obligatoire, jour férié, météo défavorable
- **G. Argent** — prix manquant, budget dépassé, avance déséquilibrée, solde
  non réglé, taux de change absent
- **H. Groupe** — participant absent d'un titre de transport, réservation
  partielle, invitation non acceptée, profil non renseigné

Je peux te fournir le catalogue complet (une phrase + données requises par
règle) si tu en as besoin.

---

## Fonctionnalité 3 — Profils de contraintes humaines

Aucune app existante ne modélise les HUMAINS, seulement les lieux. Chaque
voyageur dispose d'un profil : enfant de 4 ans, fauteuil roulant, maximum
6 km de marche/jour, végétarien, pas de réveil avant 8 h, pause de 90 min
l'après-midi, préfère les petits restaurants aux attractions touristiques.

Toute décision de l'app respecte ces contraintes en permanence, avec des
alertes du type : « Cette journée prévoit 17 km à pied alors que la limite du
groupe est de 8 km ».

Trois modes d'agrégation en groupe, dans un helper commun :
- **MIN** : valeur la plus restrictive (marche max/jour, activités max/jour)
- **MAX** : valeur la plus tardive/large (heure de réveil)
- **ANY** : vrai si au moins un voyageur est concerné (fauteuil, allergie)

Calcul de la marche : somme des `route_legs` piétons du jour + marge de
déambulation par lieu (un musée = 1 à 2 km non comptés par le routeur).
Source : **OpenRouteService**, résultats mis en cache dans `route_legs`.

---

## Fonctionnalité 4 — Coffre-fort documents

Passeports, CNI, visas, CEAM, assurances, permis, carnets de vaccination.
Les dates d'expiration alimentent directement le moteur de règles (famille C).

### Contraintes de sécurité NON NÉGOCIABLES
- Bucket **privé** Supabase Storage, accès par URL signée à TTL court (60 s)
- **Chiffrement côté client avant upload** : AES-GCM, clé dérivée par PBKDF2
  depuis une passphrase utilisateur. Le serveur ne voit jamais le clair.
- Numéros de documents chiffrés en base, jamais stockés en clair
- Partager un voyage ≠ partager les documents : deux permissions distinctes
- Aucune miniature générée dans un CDN
- Données de santé / mobilité dans une table SÉPARÉE avec ses propres policies
  (catégorie sensible au sens du RGPD)

### Choix écarté, à ne pas me re-proposer
**iExec / DataProtector** a été évalué et écarté :
- Le stockage IPFS/Arweave est immuable → incompatible avec le droit à
  l'effacement RGPD sur des données sensibles
- La donnée n'est lisible que dans une enclave TEE via une iApp → afficher un
  PDF exigerait de soumettre une tâche de calcul
- Impose un wallet, du RLC et du gas à chaque membre de la famille

---

## Fonctionnalité 5 — Plan et argent fusionnés

Le trou du marché : les apps qui planifient ne gèrent pas l'argent, celles qui
gèrent l'argent ne planifient pas. Chaque réservation ou dépense porte un payeur
et une répartition entre participants.

- Le taux de change est **FIGÉ à la date de la dépense** (`fx_rate` +
  `amount_base` stockés), jamais recalculé au taux du jour.
- Solde final simplifié : algorithme de compensation minimisant le nombre de
  virements.
- Le prix extrait par le parsing alimente automatiquement le budget engagé.

---

## Stack technique retenue

- **Monorepo** : Turborepo + pnpm
  `apps/web`, `apps/mobile`, `apps/api` | `packages/db`, `packages/shared`,
  `packages/ui`
- **Web** : Next.js 16 (App Router), TypeScript strict, Tailwind v4, shadcn/ui
- **State** : TanStack Query (serveur) + Zustand (client)
- **Formulaires** : React Hook Form + Zod
- **API** : tRPC (type-safety partagée web/mobile)
- **DB** : PostgreSQL via Supabase, ORM Drizzle
- **Auth & permissions** : Supabase Auth + Row Level Security
- **Fichiers** : Supabase Storage, buckets privés, chiffrement client
- **Dates** : Luxon — stockage UTC + fuseau IANA de l'événement, affichage en
  heure locale DU LIEU
- **LLM** : Vercel AI SDK, OpenRouter en évaluation puis fournisseur direct
- **Réception d'emails** : Cloudflare Email Routing → Worker → webhook
- **Itinéraires piétons** : OpenRouteService, cache en base
- **Mobile (phase 2, même monorepo)** : Expo + Expo Router + NativeWind

### Données de lieux — approche hybride
- **Google Places** pour l'autocomplétion et la recherche.
  ⚠️ SEUL le `place_id` est stocké durablement, conformément aux conditions
  d'utilisation de Google. Aucun nom, horaire ou coordonnée n'est mis en cache
  au-delà de la durée autorisée.
- **OpenStreetMap** (via Overpass) comme référentiel PERSISTANT, licence ODbL.
  C'est OSM qui alimente le moteur de règles, car ses tags couvrent exactement
  mes besoins : `wheelchair`, `diet:vegetarian`, `diet:vegan`, `stroller`,
  `opening_hours`. Google n'expose pas ces informations de façon exploitable.
- Google = moteur de recherche. OSM = base de connaissance.

---

## Contraintes d'architecture

- API totalement découplée du front : l'app Expo devra la consommer sans
  réécriture de logique métier.
- Types TypeScript, schémas Zod ET moteur de règles partagés via
  `packages/shared`.
- Modèle polymorphe pour les réservations : table `bookings` commune
  (id, trip_id, type, start_at, end_at, timezone, confirmation_number, status,
  price, currency) + détails spécifiques en JSONB validé par un schéma Zod
  discriminé sur `type`.
- Tables identifiées comme nécessaires par le catalogue de règles :
  `profiles`, `traveler_profiles`, `traveler_dietary`, `traveler_health`,
  `trips`, `trip_participants`, `bookings`, `booking_travelers`, `places`,
  `route_legs`, `country_rules`, `travel_documents`, `family_links`,
  `expenses`, `expense_shares`, `raw_ingestions`.
- Gestion rigoureuse des fuseaux horaires. **C'est le point le plus critique
  du projet** : stockage UTC + fuseau IANA du lieu, résolu depuis le code IATA
  ou les coordonnées, jamais deviné par le LLM.

---

## Ordre de construction prévu

1. Schéma + RLS + CRUD manuel
2. Moteur de règles structurelles (familles A et B)
3. Profils voyageurs + règles humaines (familles D et E)
4. Coffre-fort documents + règles documentaires (famille C)
5. Dépenses & partage (famille G)
6. Parsing LLM

Le parsing est VOLONTAIREMENT en dernier : tant que le schéma bouge, chaque
changement casserait le parser. Je stabilise le modèle avec de la saisie
manuelle, puis j'automatise l'entrée.

---

## Mon niveau

TRÈS à l'aise : React, TypeScript, Next.js, React Native.
Très bon en SQL (schémas, requêtes complexes, index).
Moins à l'aise : architecture backend, infra, queues, DevOps, sécurité
applicative, RLS Postgres, opérations LLM.

En conséquence :
- Ne m'explique pas les bases de React/TS/Next/RN, ni la syntaxe SQL. Va droit
  au but sur ces sujets.
- Sois en revanche pédagogue et détaillé sur : les policies RLS, l'architecture
  des jobs asynchrones, le chiffrement, la gestion des secrets, le déploiement,
  et le pipeline LLM.
- Pousse-moi si un choix que je fais est mauvais. Je préfère un désaccord
  argumenté à une validation complaisante.

Format attendu : markdown scannable (titres, tableaux, listes), code commenté,
une décision à la fois, et une seule prochaine étape concrète en fin de réponse.

---

## Ma demande pour cette conversation

[À COMPLÉTER — exemples :
 - « Écrivons le schéma Drizzle complet, en commençant par le noyau
   profiles / trips / trip_participants / bookings / booking_travelers,
   avec les policies RLS du partage de voyage. »
 - « Concevons l'architecture du pipeline d'ingestion : Cloudflare Email
   Routing → queue → extraction → validation → triage par confiance. »
 - « Implémentons le moteur de règles : structure de packages/shared/engine,
   typage des règles, helper d'agrégation MIN/MAX/ANY, et les 5 premières
   règles de la famille A. » ]