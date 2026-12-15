# Worklog — v0.1.1 (in progress)

## Added
- **Skill vinted-sync : ouvrir le suivi du colis avant de le déclarer bloqué** (benglut,
  27/10) : l'API `shipment` ne montre que les étapes Vinted, les scans du transporteur sont
  dans « Suivre le colis » ; vérifier aussi le pays du vendeur (`.agents/skills/vinted-sync/SKILL.md`).
- **Règles de l'agent : une règle = un fichier** (demande de benglut, 19/10) : `.agents/rules/`
  (langue, pnpm, shell, attribution, données, possession, rien d'inventé, secrets, vérifier,
  Vinted) ; le §8 de `CLAUDE.md` devient l'index, sans historique « superseded » ; `AGENTS.md`
  renvoie à l'index au lieu de recopier des règles périmées (« jamais d'édition des JSON »,
  « jamais de push sans ordre », workflow git d'avant D1). `check-drift` échoue si une règle
  manque à l'index ou si l'index cite un fichier absent, et vérifie les chemins cités dans
  les règles.
- **Jeton d'API Cloudflare de la CLI** (demande de benglut, 19/10) : `CLOUDFLARE_API_TOKEN` et
  `CLOUDFLARE_ACCOUNT_ID` dans `.env` (ignoré par git) remplacent `wrangler login`, qui
  expirait ; signalé sur la page « </> Dev » (carte Sécurité, `DevView.tsx`), dans
  `.env.example` et `CLAUDE.md`.
- **Amiibo en laine = figurines** (demande de benglut, 17/10) : les Yoshi de laine, le Méga
  Yoshi et Poochy passent dans le groupe « Figurines » du catalogue et de la page Amiibo
  (`AMIIBO_TYPE_GROUPS`, `typeGroupOf`, `src/lib/amiibo.ts`) ; « Autres » ne garde que les
  bracelets Power-Up et les blocs en bois. Nabiru renommé « Navirou », son nom français
  (curation `amiibo-extras.json`, alias « nabiru » conservé pour la recherche).
- **Amiibo polyvalents** (demande de benglut, 15/10) : sous chaque carte amiibo du catalogue,
  le nombre de jeux compatibles et combien sont dans la collection (« 43 jeux · 16 des
  miens ») ; nouveau tri « Les plus polyvalents » / « Compatibles avec mes jeux » (paramètre
  `tri` dans l'URL). `CatalogView.tsx` : `myCompatGames`, `compatCounts`.
- **Annonces suivies dans la fiche** (demande de benglut, 14/10) : la collection `listings`
  (déjà servie par `GET /api/vault`) est typée dans `VaultData` (`api.ts`) et affichée dans
  la fiche d'un jeu ou d'un amiibo (`ListingsSection`, `GameDetail.tsx`) : lien vers l'annonce
  Vinted/Amazon, prix affiché, date du relevé, note ; les annonces closes ou écartées
  passent en fin de liste, prix barré. Les chasses y notent désormais chaque annonce
  repérée : il ne reste qu'à vérifier si elle est encore en ligne.
- **Prix Amazon.fr des amiibo** (demande de benglut, 14/10) : relevé des pages de résultats
  Amazon.fr (`scripts/catalog/amazon-amiibo-raw.tsv`), correspondance ASIN → amiibo vérifiée
  à la main (`amazon-amiibo-map.json`, lots et accessoires exclus, imports japonais marqués),
  `scripts/catalog/amazon-amiibo.ts` → `public/catalog/amiibo-amazon.json` (156 amiibo ; version
  européenne préférée à un import ; relevé fait sur un compte Amazon Business, donc HT : le
  script stocke le TTC, ×1,2). Affiché sous chaque carte du catalogue amiibo et dans la
  fiche (lien vers l'offre, date du relevé) : `useAmazonPrices` / `AmazonPrice`
  (`AmiiboCompat.tsx`), `CatalogView.tsx`, `CatalogEntryPanel.tsx`. Cotes `amazon-fr` (neuf)
  ajoutées dans la base pour les amiibo suivis.
- **Amiibo** (demande de benglut, 13/10) : nouveau type d'entrée `amiibo` (`ENTRY_KINDS`,
  `src/lib/schema.ts`) et console `amiibo` (créée dans D1 via le MCP ; `pnpm d1 pull`
  avant toute commande `pnpm vault`). Les amiibo se possèdent, se mettent en wishlist et
  se valorisent comme les jeux, mais ne comptent pas dans « jeux possédés » ni dans la
  wishlist de jeux (`stats.ts` : `collectibles` / `games`, compteur `ownedAmiibo`).
  Catalogue complet des 950 amiibo (figurines, cartes, laine, bracelets, blocs) et table
  de compatibilité avec 132 jeux Switch / Switch 2 / 3DS / Wii U, depuis AmiiboAPI
  (`scripts/catalog/fetch-amiibo.ts` → `public/catalog/amiibo.json`, `amiibo-compat.json`).
  Rapprochement jeux de la base ↔ titres anglais d'AmiiboAPI : titre, alias, table FR → EN,
  suffixe « Nintendo Switch 2 Edition » ignoré (`src/lib/amiibo.ts`, test
  `tests/amiibo.test.ts`). Interface : onglet amiibo du Catalogue (hors « Toutes ») avec
  filtres « Compatible avec… » (mes jeux d'abord) et Série ; fiche d'un amiibo = jeux
  compatibles et ce qu'il débloque ; fiche d'un jeu = amiibo compatibles, possédés en tête
  (`src/components/game/AmiiboCompat.tsx`, `CatalogView.tsx`, `CatalogEntryPanel.tsx`,
  `GameDetail.tsx`). CLI : `--kind amiibo`. Page **Amiibo** à part dans le menu
  (retour de benglut : « il faut séparer les amiibo des jeux ») : possédés, en route,
  wishlist, et pour chacun les jeux de la collection où il sert
  (`src/app/amiibo/page.tsx`, `AmiiboView.tsx`, icône `AmiiboIcon`) ; Collection,
  Wishlist, tableau de bord et statistiques ne montrent plus que les jeux
  (`kind === "game"`).
- **Catalogue Switch : jeux en boîte manquants, tiers S à D, pastille boîte FR**
  (demande de benglut, 12/10). L'eShop range en « dématérialisé » des jeux sortis en
  cartouche (Persona 5 Royal, Return to Monkey Island, Les Chevaliers de Baphomet 5,
  Stardew Valley…). En croisant `switch-digital` avec nswdb (cartouches) et
  quelques vérifications manuelles, 341 jeux remontent dans `switch` (1 396 → 1 738),
  jaquette comprise. Les Boucliers de Quetzalcoatl : Reforged, encore absent de l'eShop,
  est ajouté à la main. Chaque jeu Switch physique porte une pastille `b` :
  `fr` (boîte française, 1 402), `eu` (boîte européenne multilingue, jeu en français,
  jaquette à vérifier au dos, 127), `etr` (import seulement, 209). Seules les vraies
  cartouches nswdb comptent (série `LA-H-`) : la base recense aussi des copies eShop. Tiers repris sur le
  consensus Metacritic/OpenCritic (S ≥ 90, A 85-89, B 78-84, C 70-77, D < 70) :
  237 jeux Switch et 51 jeux Switch 2 (auparavant 30, Switch seule). Corrections au
  passage : Xenoblade 3, Metroid Dread et Hollow Knight de S à A ; Splatoon 2/3,
  Xenoblade 2, Octopath Traveler et Pokémon Arceus de A à B. Données
  `scripts/catalog/switch-curation.json` et `quality-map.json`, appliquées par
  `scripts/catalog/curate-switch.ts` (idempotent, aussi appelé en fin de
  `fetch-eshop-catalog.ts`). Catalogue : pastille sous la jaquette, filtre « Boîte »
  (paramètre d'URL `boite`), mention sur la fiche. Les cartes affichent désormais
  tous les états des exemplaires (Possédé, Reçu, Expédié, Commandé, Wishlist…) et
  plus seulement Possédé/Wishlist : un jeu commandé n'apparaissait sans aucune
  pastille (retour de benglut sur Xenoblade 3). `displayStatuses` dans
  `src/lib/catalog-match.ts`, test `tests/catalog-statuses.test.ts`
- **Serveur MCP GameVault** (`scripts/mcp/server.ts`, `docs/mcp.md`) : un agent lit
  et écrit la base en ligne sans `d1 pull/push`. Outils `search_games`, `inspect`,
  `get_record`, `add_order`, `transition_order`, `update_record`, `create_record`,
  `change_log`. Accès par `Authorization: Bearer` limité à `/api/`, secret Pages
  `MCP_TOKEN` (≥ 32 caractères, comparaison en temps constant, `src/server/auth.ts`,
  `functions/_middleware.ts`) ; écritures journalisées avec l'auteur `mcp` (paramètre
  `actor` de `src/server/store.ts`). Nouveau `POST /api/add-order`
  (`functions/api/add-order.ts`) : commande, lignes d'inventaire et vendeur en un seul
  batch D1. `add-order` de la CLI et de l'API partagent `src/lib/orders.ts`
  (`planAddOrder`, `freeInventoryId`, `referenceSynthetique`). Tests
  `tests/orders.test.ts`, `tests/mcp-auth.test.ts`. Dépendance de dev
  `@modelcontextprotocol/sdk`
- **Copie privée en ligne sur Cloudflare** (https://gamevault-ehn.pages.dev) :
  Pages + base D1 `gamevault` (Europe de l'Ouest), offre gratuite. Toute page et
  toute requête passent par une connexion Google réservée à une seule adresse
  (`functions/_middleware.ts`, `src/server/auth.ts` : ID token vérifié chez
  Google, cookie de session signé HMAC 30 jours, écritures exigeant l'en-tête
  `x-gv-request`). API `GET/POST /api/<collection>`, `GET/PUT/DELETE
  /api/<collection>/<id>`, `GET /api/change-log` : validation Zod identique au
  CLI, contrôle des références, journal `change_log` écrit dans le même batch
  (`src/server/store.ts`). Schéma `migrations/0001_init.sql`. Synchronisation
  `pnpm d1 push|pull` (`scripts/d1/sync.ts`) : push refuse d'écraser des
  modifications faites en ligne non rapatriées. Déploiement `pnpm deploy:cf`
  (`scripts/cloudflare/deploy.ts`) : les 35 000 jaquettes du catalogue restent
  servies par GitHub Pages, plafond Pages de 20 000 fichiers. Page de connexion
  `public/connexion/`. Client OAuth « GameVault Web » dans le projet Google Cloud
  `gamevault-511106` du compte Gmail (audience externe, mode test, seul
  utilisateur test benglut@gmail.com), identifiant dans `GOOGLE_CLIENT_ID`
  (`wrangler.toml`)
- **Jaquettes nettes et fiches pensées par console** (retour de benglut : « tout est
  flou » dans le catalogue). Cause : toutes les jaquettes étaient des copies de
  160 px affichées à 200-400 px. Chaque entrée du catalogue porte désormais l'adresse
  de son original (`u`, libretro pleine résolution ou packshot eShop, `sq` pour les
  icônes carrées) via `scripts/catalog/add-source-urls.ts` (35 305 entrées) ; la
  collection obtient les siennes par rapprochement (`scripts/covers/build-sources.ts`
  → `public/covers/sources.json`, 507 jeux sur 602). `CoverImage` affiche la copie
  locale tout de suite puis l'original redimensionné à la taille affichée (×2 Retina)
  par wsrv.nl, en entier sur un fond flou de la même image (plus de recadrage).
  Proportions mesurées par console (`src/lib/platform-format.ts` : Switch 0,62,
  GameCube 0,71, GB/GBA 1, DS 1,11, 3DS 1,14, N64 1,43) : la grille filtrée sur une
  console prend son format ; la fiche (`CoverHero`) dimensionne la jaquette selon le
  format (paysage, carré, portrait), teinte le fond de la couleur de la gamme et
  nomme le type de boîte. Nouvelle fiche catalogue (`CatalogEntryPanel`) pour un jeu
  absent de la base : ajout à la wishlist en un clic ou avec détails. Badges du
  catalogue déplacés sous la jaquette (le bandeau de la boîte reste lisible)
- **Page « </> Dev »** (`/dev`) : architecture, stack avec logos et versions,
  consommation face aux quotas gratuits Cloudflare (stockage D1, lignes lues et
  écrites sur 24 h, fichiers par déploiement), mesures du navigateur, tables D1 en
  direct (`GET /api/dev`), fichiers du repo de données, code par zone, catalogue,
  pages, API, commandes, secrets et consoles d'administration, et une carte
  « Hébergement et coûts » (chaque service, où il tourne, offre et limites, coût :
  0 € par mois ; ce qui ferait payer). Fiche figée à chaque
  déploiement par `scripts/cloudflare/dev-info.ts` (`out/dev-info.json`)
- **Logos SVG** (`src/components/BrandLogos.tsx`) : officiels via simple-icons (Vinted,
  eBay, Rakuten, Fnac et la stack), marques dessinées pour Amazon, Micromania,
  Leboncoin, Cdiscount, Nintendo, Playwright. Places de marché affichées avec leur
  logo (commandes, tableau de bord, fiche) ; la fiche jeu et la fiche catalogue
  proposent Vinted, Micromania et Amazon côte à côte (règle de comparaison de prix)
- **Statistiques lisibles** : Complétude et État ne sont plus des barres empilées
  mais des listes ordonnées (du plus complet au moins complet, du neuf à l'abîmé),
  part des exemplaires renseignés, non renseignés mis à part (`RankedShare`). Les
  achats par plateforme passent en classement avec logos
- **Refonte complète de l'interface en application privée et en direct** (ordre
  de benglut : « interface moderne et fluide, stats, dashboard, courbes et
  graphiques » ; collection privée uniquement). Toute la base est chargée en une
  requête (`GET /api/vault`, `functions/api/vault.ts`) dans `VaultProvider`
  (`src/components/vault/`) : une modification se voit aussitôt sur toutes les
  pages. Cadre `src/components/shell/` : menu latéral groupé, recherche globale
  ⌘K / Ctrl+K / « / » (jeux, pages, « Nouveau jeu »), onglets du bas sur
  téléphone, notifications. Pages (`src/components/views/`) : Tableau de bord
  (valeur de la collection en chiffre phare, courbe valeur vs dépensé cumulé,
  tuiles avec tendance, dépenses par mois, répartition par console, commandes
  en route, à chasser, derniers arrivés, à faire, activité), Statistiques
  (nouvelle : période 12/24 mois/tout, valeur et dépenses cumulées, taille de la
  collection, arrivées par mois, exemplaires et valeur par console, complétude,
  état, qualité, pièces les plus cotées, meilleures affaires), Ma collection
  (grille ou liste, recherche, périmètre possédés/en route/tout, puces console,
  complétude, tri, filtres « à vérifier », « sans cote », « doublons »),
  Wishlist (budget estimé, priorités, groupes), Commandes (chiffres clés, en
  cours avec expédiée/reçue/annulée à une date choisie via `POST
  /api/order-transition/<id>`, dépenses par mois, plateformes et vendeurs,
  historique filtrable dépliable), Catalogue (rapprochement avec la base calculé
  dans le navigateur, ajout d'un jeu absent d'un clic), Estimateur, Historique
  (par jour, en ligne ou agent), Jeu (`/jeu/?id=`). La modification se fait dans
  le panneau du jeu (`src/components/game/`) : exemplaires, fiche, ajout à la
  wishlist ou d'un exemplaire, cotes, estimateur, commandes liées. Graphiques
  maison en SVG (`src/components/charts/`) : palette catégorielle validée sur le
  fond `#12141d`, un seul axe, infobulle partout. Calculs purs et testés :
  `src/lib/collection.ts`, `src/lib/quotes.ts`, `src/lib/stats.ts`
  (`tests/stats.test.ts`). Tests e2e réécrits avec l'API simulée
  (`e2e/fixtures/vault.ts`). Le site public GitHub Pages ne publie plus que les
  jaquettes du catalogue (`.github/workflows/deploy.yml`). 11 pages exportées au
  lieu de 618
- **`pnpm vault inspect games --tier S --missing`** : deux filtres ajoutes a
  `inspect` (`scripts/vault/index.ts`). `--tier` filtre sur le niveau de qualite
  (S = incontournable, jusqu'a D), `--missing` ne garde que les titres dont aucun
  exemplaire n'est en possession, et la colonne `rang` est desormais retournee
  pour chaque jeu. C'est la requete « qu'est-ce qui manque a la collection » qui
  etait refaite a la main a chaque chasse ; `--tier` vaut aussi sur `inventory`
- **Professeur Layton et le Nouveau Monde a Vapeur** (Switch, 2025) ajoute au
  catalogue et a la wishlist : la serie est complete sur DS et 3DS, c'est le
  seul episode manquant
- **The Legend of Zelda: The Wind Waker** (GameCube) remis en wishlist. Rang S,
  sa seule entree d'inventaire etait une commande annulee : le titre etait donc
  sorti du radar de chasse sans que rien ne le signale
- **Mario Strikers: Battle League Football** et **Mario + Lapins Crétins Sparks
  of Hope** (Switch) créés au catalogue et mis en wishlist, repérés dans le
  dressing de gagadu98
- Paper Mario: The Origami King (Switch) remis en wishlist : sa seule entrée
  était un exemplaire remboursé
- Lot de 12 jeux proposé à **gagadu98** (conversation 25275301922) : 75 € demandés
  sur une annonce unique en taille de colis « petit », pour 152 € affichés
  (129,20 € avec sa remise lot de 15 %). Passer par une annonce unique permet de
  descendre sous le plancher d'offre Vinted (77,52 € sur ce lot). Les 12 jeux ont
  été retenus sur 44 après vérification photo : 14 écartés pour cartouche seule,
  boîte UK, US ou espagnole, code au lieu de cartouche ou mauvais jeu dans la boîte
- Offre de **16 €** sur le lot Paper Mario: The Origami King + 1-2 Switch chez
  thesmil (Quimper, conversation 25276090162), affiché 24,50 € (23,27 € avec la
  remise lot). Paper Mario : boîte FR vérifiée, marché n=87, médiane 20 €
- Balayage complet de la wishlist DS/3DS/Switch (45 titres, 2 703 annonces) :
  une seule affaire propre sous le marché, tout le reste sous le q1 était un
  piège (import US/JP, cartouche seule, boîte vide, code). 330 favoris ajoutés
  sur les annonces les moins chères de chaque titre pour déclencher des offres
  vendeur
- Offres envoyées le 23/09 après-midi : Metroid Prime 4 Switch 2 Edition 28 €
  (louistiti92, affiché 34 €), Kirby Air Riders neuf 28 € (omimar94, 32 €),
  Kirby Air Riders complet 26 € (seleste19230, 32 €), Phoenix Wright Trials and
  Tribulations 58 € (mareck86, 88 €, boîte FR vérifiée) et Animal Crossing New
  Horizons 22 € (lebazardugamer, 27 €, photo du dos demandée). gagadu98 a refusé
  le lot de 12 jeux à 75 €
- Série Kirby complétée en wishlist (Kirby en boîte sur DS, 3DS, Switch et
  Switch 2, hors ceux déjà possédés) : Kirby : Le Pinceau du Pouvoir et Kirby :
  Les Souris Attaquent (DS), Kirby Star Allies et Kirby's Return to Dream Land
  Deluxe (Switch), Kirby et le Monde Oublié Nintendo Switch 2 Edition (`playsOn`
  switch + switch2). Offre de 21 € sur un Kirby Star Allies en boîte FR
  (laurianne06220, 27 €, 31 jours en ligne). Les Kirby uniquement en
  téléchargement (Fighters 2, Dream Buffet, Super Kirby Clash, Team Kirby Clash
  Deluxe, Blowout Blast…) ne sont pas ajoutés : il n'en existe pas de boîte
- Quatre achats Vinted validés par benglut le 23/09, enregistrés en `ordered` :
  Kirby Air Riders neuf (omimar94, offre 28 € acceptée, 32,98 € tout compris),
  Team Sonic Racing (ludo50700, offre vendeur 9 €, 13,03 €), Kirby et le Monde
  Oublié complet FR (hrs_shop, 27 €, 31,93 €) et Metroid Prime Remastered
  complet FR (saphosa, offre vendeur 28 €, 32,98 €). Yoshi's Crafted World ajouté
  en wishlist. Offres Kirby Air Riders concurrentes retirées par message
  (seleste19230, lazzz21)
- Lot snakeplissken8 (Away Shuffle Dungeon, Rodea, Ninjatown) passé en
  `delivered`, Metroid Prime Federation Force (probotec62) en `fulfilled`
- Trois nouveaux achats validés le 23-24/09 : Metroid Prime 4: Beyond Nintendo
  Switch 2 Edition (louistiti92, 30 €, 35,08 € — fiche créée en `switch2` avec
  `playsOn` switch + switch2, phrase de compatibilité lue sur la jaquette),
  Mario Strikers Battle League (pastool, 19 €, 23,53 €, complet FR vérifié) et
  Kirby Star Allies (codrt000, 26 €, 30,88 €, dos FR vérifié). Yoshi Touch & Go
  remis en wishlist (sa seule entrée était un remboursement)
- Yoshi Touch & Go (DS) acheté chez justy013 à 10 € (14,08 € tout compris),
  complet PAL avec notice et cartouche ; marché n=106, médiane 17 €. Langue du
  dos de boîte non photographiée, à vérifier à réception
- Kirby : Les Souris Attaquent (DS) acheté chez charlie.harper au prix affiché
  64,99 € (72,13 € tout compris), seul exemplaire complet FR/multilingue de
  Vinted. Synchronisation des statuts sur Vinted : 5 commandes passées en
  `fulfilled`, 6 en `delivered` (Xenoblade 3D, Micro Maniacs, Sonic Mania Plus,
  Hyrule Warriors Legends, Luigi's Mansion 3, Metroid Prime Hunters)
- Apollo Justice: Ace Attorney (DS) créé au catalogue et mis en wishlist. Yoshi
  Touch & Go et Mario Strikers passés en `fulfilled`. mareck86 a refusé 68 € pour
  Phoenix Wright Trials and Tribulations ; mr.offspring vend la série Ace Attorney
  DS complète, les trois boîtes vérifiées FR (multilingue pour AA et JFA, FR pour T&T)
- **Plus aucune fiche sans illustration** (`public/covers/`) : 9 packshots Switch
  via l'eShop, puis 18 posées à la main avec `set-cover` — Sparks of Hope, Kirby Air
  Riders, Metroid Prime 4 et Kirby Monde Oublié Switch 2 Edition depuis des photos
  d'annonces Vinted de boîtes FR (l'eShop n'a pas de packshot Switch 2), So Blonde
  recadrée depuis la photo de l'annonce achetée, et les 13 consoles et accessoires
  depuis Wikimedia Commons (miniatures 960 px : la taille 800 px renvoie HTTP 400)
- Statuts Vinted synchronisés le 27/09 : 8 commandes passent en `delivered`
  (Castlevania, Federation Force, Sonic Superstars, Sonic Classic Collection,
  Octopath Traveler, lot enzor944, Super Mario Odyssey, Mario Strikers), 3 en
  `fulfilled` (Kirby Air Riders, Kirby Monde Oublié, Kirby Star Allies)
- The Legend of Zelda: Skyward Sword HD (Amazon, 403-5291269-6937148) passé en
  `delivered`, livré le 21/09 selon la page de commande Amazon
- Jaquettes des 5 jeux Switch 2 remplacées par les packshots officiels des boîtes
  françaises (fiches Amazon.fr, fond blanc, 800 px) : Kirby Air Riders, Metroid
  Prime 4 et Kirby Monde Oublié Switch 2 Edition, Final Fantasy VII Rebirth et
  Remake Intergrade. Les photos d'annonces Vinted posées la veille étaient de
  travers et mal éclairées
- Console Nintendo Switch 2 : photo Wikimedia remplacée par la boîte officielle
  (fiche Amazon.fr)
- Deux achats du 27/09 : Spyro Reignited Trilogy (vt45100, offre 12 € acceptée,
  16,18 € tout compris) et Mario + Lapins Crétins Sparks of Hope édition Cosmique
  (ederiv, 9,58 €, 13,64 €). Code Name S.T.E.A.M. enfin remboursé (commande du
  02/09, annulée le 27/09). Synchronisation du 30/09 : 6 commandes livrées
  (Spyro Eternal Night, lot bonpoil52220, Metroid Prime Remastered, Metroid Prime
  4, Yoshi Touch & Go, Kirby Les Souris Attaquent), RE Mercenaries et Spyro
  Reignited expédiés. Kirby Le Pinceau du Pouvoir vendu à quelqu'un d'autre
- The Witcher 3: Wild Hunt - Complete Edition (Switch) créé au catalogue et
  commandé d'occasion chez Micromania Toulouse-Fenouillet le 30/09 (commande
  264780415, 44,99 €, retrait en magasin) ; illustration carrée de l'eShop faute
  de packshot. Contre-offre de 140 € envoyée à mr.offspring pour le lot des 4 Ace
  Attorney DS, après son refus de 125 €
- Favoris en masse du 30/09 : 20 annonces Kirby's Return to Dream Land Deluxe
  (Switch, dernier Kirby manquant, médiane 41 € sur 53 annonces) et 209 annonces
  sur 24 autres titres de la wishlist DS/3DS/Switch, pour déclencher des offres
  vendeur
- Sonic Frontiers (Switch) acheté le 30/09 chez neeflex après une discussion
  ouverte par le vendeur : 10 € négociés, 14,08 € tout compris (commande
  22739196750, statut ordered). Offres vendeur reçues après les favoris triées :
  retenues Kirby RTDL Deluxe (35 € et 38 €, boîtes FR confirmées) et Hotel Dusk
  (20 €, boîte à vérifier) ; écartées les cartouches seules, boîtes étrangères,
  boîtes vides et jaquettes imprimées
- Kirby's Return to Dream Land Deluxe (Switch) acheté le 30/09 chez
  jonathan6273030 : 35 € (offre du vendeur), 40,33 € tout compris, statut
  ordered. Référence = identifiant de conversation 25451979223, l'API des
  transactions étant bloquée ce jour-là. Tous les Kirby Switch sont désormais
  possédés ou commandés
- Sonic Superstars (chacharose18, commande 22408539195) : colis jamais retiré au
  point relais, renvoyé à la vendeuse le 01/10, remboursement attendu. La base le
  donne encore livré (erreur de la synchro du 30/09) ; passer `refund-order` dès
  le remboursement
- Lot des 4 Ace Attorney DS acheté le 01/10 chez mr.offspring (Phoenix Wright
  Ace Attorney, Justice for All, Trials and Tribulations, Apollo Justice) : offre
  de 140 € acceptée après un refus à 125 €, pour 178 € affichés ; 151,68 € tout
  compris, réparti au prorata des prix affichés (commande 25320211450, statut
  ordered)
- Synchronisation du 01/10 : 6 commandes livrées (Spyro Reignited Trilogy,
  Kirby Air Riders, Team Sonic Racing, Kirby Star Allies, Kirby et le Monde
  Oublié, RE The Mercenaries 3D), 2 expédiées (Kirby's Return to Dream Land
  Deluxe, Sonic Frontiers)
- Wishlist nettoyée de 3 doublons : Metroid Prime 4 (Switch, la Switch 2 Edition
  est possédée), Kirby et le Monde Oublié Switch 2 Edition (version Switch
  possédée), Paper Mario: The Thousand-Year Door (doublon anglais de La Porte
  Millénaire, GameCube)
- Favoris Vinted du 02/10 : 363 favoris retirés sur des jeux déjà possédés ou
  commandés (même plateforme), environ 510 ajoutés sur 103 titres de la wishlist,
  dont une quinzaine pour Paper Mario : La Porte Millénaire GameCube. Leçons sur
  les limites de l'API dans `.agents/skills/vinted-hunt/LEARNED.md`
- Paper Mario: The Origami King (Switch) acheté le 02/10 chez rayou-57 : boîte FR
  complète vérifiée sur photos, 15 € (marché 20 €), 19,33 € tout compris
  (commande 22790626540, statut ordered)
- Wishlist élargie le 02/10 (consigne : tout Mario, Zelda et Donkey Kong sur DS,
  3DS, Switch et Switch 2) : 27 jeux créés au catalogue et ajoutés en wishlist.
  Switch : Super Mario Party, Super Mario Party Jamboree, New Super Mario Bros. U
  Deluxe, Mario Tennis Aces, Mario Golf: Super Rush, Mario & Sonic Tokyo 2020,
  Princess Peach: Showtime!, Luigi's Mansion 2 HD, Hyrule Warriors: Definitive
  Edition, Hyrule Warriors : L'Ère du Fléau, Zelda: Echoes of Wisdom, Donkey Kong
  Country Returns HD. Switch 2 : Mario Kart World, Donkey Kong Bananza, Hyrule
  Warriors : Les Chroniques du Sceau, Mario Tennis Fever, Super Mario Party
  Jamboree – Switch 2 Edition. DS : Mario & Luigi : Les Frères du Temps, Mario
  Slam Basketball, Mario & Sonic aux JO, Mario & Sonic aux JO d'Hiver, Super
  Princess Peach, Donkey Kong: Jungle Climber. 3DS : Mario Golf: World Tour,
  Mario & Sonic Rio 2016, Mario & Luigi : Voyage au centre de Bowser + L'Épopée
  de Bowser Jr., Puzzle & Dragons Z + Super Mario Bros. Edition. Les éditions
  Switch 2 de jeux déjà possédés (Zelda BotW / TotK, Mario Wonder) sont laissées
  de côté. Jaquettes : eShop et libretro, Amazon.fr pour les 9 restantes
- Chasse lancée sur ces 27 titres : environ 120 favoris posés (les moins chers par
  jeu, accessoires et cartouches seules retirés après coup) ; aucune annonce sous
  le marché ne passait la vérification photo (boîtes allemandes, cartouches
  seules, coques et étuis vendus sous le nom du jeu)
- The Witcher 3: Wild Hunt - Complete Edition récupéré chez Micromania
  Toulouse-Fenouillet le 02/10 (commande 264780415 → delivered). Sparks of Hope
  (ederiv) enfin expédié le 02/10
- Code Name: S.T.E.A.M. (3DS) remis en wishlist le 03/10 après le remboursement
  de la commande annulée
- Deux achats Vinted du 03/10, expédiés le jour même : Yoshi's Crafted World
  (lulu-croissant, offre de 30 € acceptée après photo du dos FR, 35,08 € tout
  compris) et Code Name: S.T.E.A.M. neuf sous blister (emjc62, 1,50 €, 5,16 €)
- Bravely Default II (Switch) et Yoshi's Island DS ajoutés au catalogue et en
  wishlist le 05/10, avec jaquettes ; offre de lot à 50 € chez chriss-reims
  (Hotel Dusk + ces deux jeux, 57 € affichés). Repli pour Bravely : 14,99 € en
  occasion chez Micromania, retrait en magasin
- Lot chriss-reims accepté à 50 € et payé le 05/10 (Hotel Dusk, Bravely Default
  II, Yoshi's Island DS ; 57,18 € tout compris, réparti au prorata, commande
  22879496969). Mario & Sonic aux JO de Rio 2016 (3DS) acheté chez mikromania91
  (5 €, 8,83 € tout compris, commande 22864776373)
- Return to Monkey Island (Switch) ajouté au catalogue et en wishlist le 06/10 :
  seul Monkey Island sur console Nintendo (aucun sur DS / 3DS), édition physique
  en tirage limité ; Vinted 55-105 €, Amazon import 85,50 € TTC, absent de
  Micromania
- Synchro du 07/10 : New Super Mario Bros. U Deluxe acheté chez myms_64 (22 €
  proposés, 25 € contre-proposés, 29,83 € tout compris, expédié) ; Kirby RTDL
  Deluxe, Sonic Frontiers, Yoshi's Crafted World et Sparks of Hope récupérés
  (delivered) ; lot Ace Attorney expédié. 87 favoris Vinted retirés sur des jeux
  désormais possédés, 5 annonces Return to Monkey Island likées (édition Limited
  Run, dos trilingue anglais / français / espagnol)
- Synchro du 08/10 : Code Name: S.T.E.A.M. récupéré (delivered)
- Wishlist du 09/10 : 5 Chevaliers de Baphomet (Broken Sword) en boîte sur
  consoles Nintendo que la collection n'a pas : GBA (2002), Director's Cut Wii
  (2009), La Malédiction du Serpent Switch (2018), L'Ombre des Templiers :
  Reforged Switch (2024), Les Boucliers de Quetzalcoatl : Reforged Switch.
  Jaquettes libretro et Amazon.fr. 13 annonces Return to Monkey Island de plus
  en favoris Vinted (éditions standard et collector)

## Changed
- **Skill vinted-sync : nouvelle API de messagerie** (15/12). `/api/v2/inbox` répond 404
  à son tour ; la liste des achats passe par `https://api.vinted.fr/messaging/main/inbox`
  puis `…/messaging/main/conversations/<uuid>` (→ `transaction_id`). Le port n'apparaît
  plus dans `/api/v2/transactions/<id>` (`total_amount_without_tax` = offre + protection) : le total port compris se lit sur la page `/my_orders`.
  Fichier : `.agents/skills/vinted-sync/SKILL.md`.
- **Refonte complète de l'interface, niveau application grand public, en thème clair
  ET sombre** (demande de benglut, 12/10). Design system unique : jetons de couleur des
  deux thèmes dans `src/app/globals.css` (fonds, textes, ambre de marque en aplat et
  ambre « texte » plus foncé en clair, couleurs d'état, ombres, anneau de focus, palette
  des graphiques par thème), contrastes AA vérifiés par un test qui lit la feuille de
  style (`tests/theme-contrast.test.ts` : texte ≥ 4,5:1 sur toutes les surfaces, pastilles
  sur leur propre teinte, tiers S–D, séries ≥ 3:1 sur la surface des cartes). Thème :
  suit le système par défaut, sélecteur Clair / Sombre / Système dans le menu latéral et
  dans la feuille « Plus » sur téléphone, choix mémorisé (`gv-theme`), appliqué avant
  l'affichage par un script bloquant en tête de `<body>` (`src/components/theme.ts`,
  `src/components/shell/ThemeSwitcher.tsx`) ; page de connexion aux deux thèmes.
  Primitives réécrites (`src/components/ui/primitives.tsx`, `fields.tsx`) : boutons
  (primaire, secondaire, discret, danger, tailles), `IconButton`, `ButtonLink`, `Kbd`,
  `Badge` (tons, tailles), pastilles d'état / tier / priorité / boîte (`BoxBadge` sorti du
  catalogue), `PageHeader`, `SectionHeader`, `Card`, `StatTile` (icône), `StatGrid`,
  `Chip`/`ChipRow`, `Segmented`, `SearchField` (effacement), `FilterBar` collante,
  `ActiveFilter`, styles de tableau, `EmptyState`, `ErrorState`, `Skeleton`,
  `CoverGridSkeleton`, `Dialog` et `useFocusTrap` ; `Checkbox`, `sizedInput`. Plus de
  couleur en dur dans les vues. Graphiques (`src/components/charts/`) : couleurs en
  variables CSS (suivent le thème sans re-rendu), infobulle commune, lecture au clavier
  (flèches). Cadre : menu latéral avec « Nouveau jeu » en tête, recherche ⌘K, page active
  marquée, onglets du bas repensés, feuille « Plus » avec thème et déconnexion, lien
  d'évitement « Aller au contenu ». Palette ⌘K groupée (Jeux, Pages, Actions), tier
  affiché, navigation clavier annoncée. Panneau latéral et fenêtres : focus piégé puis
  rendu, Échap. Pages : tableau de bord (chiffres clés, valeur + courbe, consoles,
  raccourcis « à faire », dépenses, activité, commandes en route avec suivi en 3 étapes,
  à chasser, derniers arrivés), collection et wishlist (barre de filtres compacte et
  collante, grille ou liste aussi sur téléphone, tableau à largeurs fixes), catalogue
  (consoles en pastilles, filtres en barre, squelette de chargement, état d'erreur avec
  réessai, toutes les fonctions et paramètres d'URL conservés), commandes (suivi
  commandée → expédiée → reçue avec dates, détail des montants, historique dépliable),
  fiche jeu (chiffres en bandeau, liens marchands, édition), estimateur (verdict coloré,
  fourchette de cote avec le prix placé), historique (frise par jour), page Dev (encarts
  aux jetons). Toasts avec icône et fermeture. Fichiers : `src/app/globals.css`,
  `src/app/layout.tsx`, `src/components/theme.ts`, `src/components/icons.tsx`,
  `src/components/ui/*`, `src/components/shell/*`, `src/components/charts/*`,
  `src/components/game/*` (GameCard, CoverImage, CoverHero, SidePanel, GameDrawer,
  GameDetail, GameSheet, InventoryEditor, NewGameForm), `src/components/views/*`
  (dont `orderParts.tsx`, nouveau), `src/components/DealEstimator.tsx`,
  `src/components/MiniEstimator.tsx`, `src/components/vault/VaultProvider.tsx`,
  `public/connexion/index.html`. Corrigé au passage : le support s'affichait en anglais
  dans la fiche (« cartridge »). Tests : base de démonstration réaliste
  (`e2e/fixtures/demo-vault.ts`, 50 jeux, commandes à tous les statuts), API simulée
  partagée (`e2e/fixtures/mock-api.ts`), parcours clés (`e2e/journeys.spec.ts` : thème,
  navigation, téléphone sans défilement horizontal, filtres du catalogue, fiche au
  clavier, commandes), captures de revue à la demande (`e2e/design-review.spec.ts`,
  `DESIGN_REVIEW=avant|apres pnpm e2e design-review`, dossier `design-review/`)
- Neuf jeux passent en **rang S** (`data/games.json`), leur `qualityTier` etait
  vide : Super Mario Galaxy, Super Mario Galaxy 2, Twilight Princess et Metroid
  Prime 3 (Wii), The Last of Us et GTA V (PS3), Xenoblade Chronicles 3D (3DS),
  Final Fantasy VII Rebirth (Switch 2), Forza Motorsport 4 (Xbox 360). La base
  compte 122 titres de rang S, dont 54 manquent encore a la collection
- Lot bonpoil52220 acheté (22487221869, **21,72 €**) : So Blonde: Retour sur
  l'île et Secret Files: Tunguska, les deux CIB français vérifiés en photo.
  Premier succès de la stratégie « offre basse sur stock dormant » : ses annonces
  avaient 36 et 28 jours, le marché de So Blonde est à q1 20 € / médiane 28,95 €
- **Champ `playsOn` ajouté au modèle de jeu** (`src/lib/schema.ts`, option CLI
  `--plays-on "switch,switch2"`) : liste les consoles sur lesquelles une cartouche
  démarre quand `platformId` ne suffit pas. Motivé par les cartouches « Nintendo
  Switch 2 Edition », qui portent le logiciel Switch 1 **et** la mise à niveau
  Switch 2 et tournent donc sur les deux générations — la jaquette le dit
  explicitement sous le logo PEGI. Liste des onze éditions concernées relevée sur
  nintendo.com dans `.agents/skills/vinted-hunt/SWITCH2-EDITIONS.md`
- Parc de consoles Switch enregistré : Nintendo Switch, Switch OLED et **deux**
  Switch Lite rejoignent la Switch 2 déjà en base, soit cinq machines. Utile pour
  la chasse : la Switch Lite n'a ni sortie TV ni Joy-Con détachables, donc les
  jeux qui exigent des Joy-Con séparés ou le mode salon ne tournent que sur les
  trois autres. Les quatre Switch 1 lisent aussi tout le catalogue Switch 1,
  là où la Switch 2 seule le lirait par rétrocompatibilité
- Second Super Mario Odyssey (Switch) acheté chez thomas47474 à **24 €**
  négociés (22486465867, 28,78 € port et protection inclus) après refus de
  l'offre à 20 € et contre-offre du vendeur. Complet en boîte française : dos FR,
  notice de sécurité « France », cartouche. Marché n=78, **minimum 25 €**,
  q1 28,90 €, médiane 30 € — l'exemplaire est payé sous le plancher du marché,
  et ce plancher était une cartouche nue
- Deux réceptions validées par benglut sur Vinted et passées en `delivered` :
  lot Sonic 3 jeux (theophilec10) et Sonic X Shadow Generations (aaron_tlzze)
- Xenoblade Chronicles 3D (New 3DS) racheté chez ophe113 à **12 €** négociés
  (22486895671, 16,18 € port et protection inclus) — boîte française vérifiée
  (« UNIQUEMENT SUR New Nintendo 3DS »), cartouche `LNA-KTR-CAFP-EUR`, sans
  notice de jeu. Marché n=67, q1 20 €, médiane 22 € : payé 55 % de la médiane.
  Il remplace l'exemplaire perdu quand snakeplissken8 a annulé son lot.
  L'offre concurrente à 11 € posée le même jour chez tintinbarber a été retirée
  par message pour ne pas acheter deux fois le même jeu
- The Legend of Zelda: Skyward Sword HD (Switch) acheté sur **Amazon** 44,99 €
  (commande 403-5291269-6937148 du 19/09, livraison prévue le 20/09) — jeu créé
  en base, commande enregistrée et passée en `fulfilled`. Une offre Vinted à 25 €
  venait de partir sur le même titre : message d'excuse envoyé au vendeur dans la
  foulée pour la retirer
- Offres envoyées : 20 € sur un Super Mario Odyssey complet en boîte française
  (thomas47474, 27 € affichés), 20 € sur Hyrule Warriors L'Ère du Fléau (28,50 €)
  et 21 € sur Cadence of Hyrule (29,99 €), soit -26 % à -30 % sur l'affiché
- **Lot enzor944 pris à 99,99 €** (22434342138, 109,67 € port et protection
  inclus) après relance et contre-offre du vendeur : Professeur Layton vs Phoenix
  Wright, Star Fox Command, Crash Bandicoot N. Sane Trilogy, Super Monkey Ball
  Banana Blitz HD, Heroes of Ruin. Quatre jeux créés en base. Valeur médiane
  relevée des cinq : 146,99 € — le lot est payé 68 % de cette valeur, et les cinq
  boîtes ont été vérifiées en photo avant l'offre. **Le Layton vs Phoenix Wright
  était le dernier trou de la série : Layton est désormais complète sur DS et 3DS**
- Hyrule Warriors Legends (3DS, plumychou, 11,98 €) acheté sur l'annonce repérée à
  10 € — boîte et notice vérifiées en photo, contre un q1 à 15 € et une médiane à
  20 € sur 41 annonces
- Identifiant de commande affiché et copiable d'un clic, sur la carte de la page
  Commandes et dans le panneau de détail (`src/components/OrderId.tsx`). Il sert à
  désigner une commande sans ambiguïté dans une conversation avec l'agent, et
  c'est exactement la valeur attendue par `pnpm vault update-order --order …`.
  Le clic ne remonte pas jusqu'à la carte, qui reste cliquable pour ouvrir le
  panneau. Repli sur une copie par champ temporaire quand l'API presse-papier est
  refusée, et libellé explicite si les deux échouent
- Le doublon Resident Evil: The Mercenaries 3D s'est résolu seul : **martino59000
  a annulé** sa vente (24,06 €) et remboursé. Reste l'exemplaire pepchouk à
  20,38 €, celui qui venait de l'offre acceptée. Commande passée en `cancelled`
- Tri des favoris Vinted : 25 annonces retirées (jeux désormais achetés ou déjà
  possédés — Mercenaries, Metroid Prime Hunters, Sonic X Shadow Generations,
  Sonic Superstars, Sonic Mania, Luigi's Mansion 3, Spyro, Ni no Kuni, Octopath,
  plus un « Kingdom Hearts 358/2 Days » qui était un roman) et 6 cibles de chasse
  ajoutées : Zelda Phantom Hourglass CIB FR 34,99 €, Hyrule Warriors Legends
  boîte + notice 10 €, Layton vs Phoenix Wright 59,99 €, Hyrule Warriors L'Ère du
  Fléau 28,50 €, Skyward Sword HD 35 €, Cadence of Hyrule 29,99 €
- Deux achats supplémentaires du 20/09 : Luigi's Mansion 3 (Switch, reishi06,
  24,58 €) et Sonic Mania Plus (Switch, math33114, 17,76 €), tous deux en
  wishlist depuis le 13/08
- **Jaquettes manquantes récupérées** : `fetch-covers.ts` en a posé sept d'un coup
  (Metroid Prime Hunters, Metroid Prime Federation Force, Rodea the Sky Soldier,
  Tekken 3D Prime Edition, Away Shuffle Dungeon, Myst, Ninjatown) et
  `fetch-switch-boxart.ts` deux packshots eShop (Octopath Traveler, Luigi's
  Mansion 3, Sonic Mania). The Last of Us (PS3) posée à la main depuis la photo
  d'une annonce Vinted, le dépôt libretro ne couvrant presque pas la PS3.
  Plus aucun **jeu** acquis sans illustration ; ne restent que les dix entrées
  `hardware` (consoles, carte mémoire), qui n'ont pas de jaquette par nature
- Trois commandes du 20/09 enregistrées : Sonic Classic Collection (DS, junko997,
  14,08 € — offre à 10 € acceptée), Octopath Traveler (Switch, phillllou, 32,97 €,
  jeu créé en base, on n'avait que le II) et un **second** Resident Evil: The
  Mercenaries 3D (pepchouk, 20,38 € — offre à 16 € acceptée). Ce dernier fait
  doublon avec celui de martino59000 acheté la veille 24,06 € : l'offre à 16 €
  dormait acceptée dans la boîte de réception pendant l'achat au prix fort
- Jaquette de Sonic Origins Plus (Switch) ajoutée à `public/covers/`, recadrée
  depuis la photo d'une annonce Vinted du même coffret français
- Réconciliation complète des 88 commandes Vinted depuis juillet contre
  `orders.json` : tout concorde sur la période suivie. Quatre écarts, tous
  explicables — deux commandes annulées jamais abouties, une BD hors périmètre,
  et un lot du 22/07 antérieur au démarrage du projet
- `.claude/launch.json` ajouté : `pnpm`-free, lance `node scripts/serve-out.mjs`
  sur le port 4173 pour rouvrir le site local sans passer par un shell
- Resident Evil: The Mercenaries 3D (3DS) acheté chez martino59000 (22415828521,
  24,06 €) : boîte FR vérifiée en photo (dos français, `TSA-CTR-ABMP-FRA`),
  cartouche + notice + carte Club Nintendo. Marché n=70, q1 16 €, médiane 20 € —
  mais les quatre annonces sous 16 € vérifiées une à une sont trois cartouches
  seules et une boîte italienne : pour un complet FR, la médiane est le plancher
  réel. La ligne d'inventaire passe de `wishlist` à `ordered`
- Commande de remplacement chez snakeplissken8 (22429455765, **34,05 €**) :
  Away Shuffle Dungeon 12,99 €, Rodea the Sky Soldier 9,99 €, Ninjatown 4,99 €,
  soit les trois rescapés du lot annulé, réenregistrés par le vendeur sous de
  nouveaux identifiants d'annonce. Les trois sont sous le q1 de leur marché
  (Away Shuffle : minimum des 12 exemplaires en vente, médiane 24 €).
  So Blonde et Xenoblade Chronicles 3D, vendus en main propre par le vendeur,
  repassent en `wishlist`
- Lot snakeplissken8 **annulé par le vendeur le jour même** (« il me manque un
  jeu que j'avais vendu en main propre » — So Blonde et Xenoblade Chronicles 3D
  partis hors Vinted). Remboursement validé, commande passée en `cancelled`, les
  5 lignes d'inventaire repassées en `cancelled`. Les 5 jeux restent en base,
  Rodea, Away Shuffle Dungeon et Ninjatown toujours en vente chez ce vendeur
- Lot snakeplissken8 (5 jeux, 55,03 € port et protection inclus, commande
  22416001431) : So Blonde Retour sur l'île (DS), Away Shuffle Dungeon (DS),
  Rodea the Sky Soldier (3DS), Ninjatown (DS), Xenoblade Chronicles 3D
  (New 3DS). Les 5 titres créés dans `games.json`, 5 lignes d'inventaire en
  `ordered`, vendeur `seller_snakeplissken8` créé. Vendeur sans remise lot et
  « prix ferme » : lot pris au prix affiché, chaque titre restant sous la
  médiane relevée (Xenoblade 3D 9,99 € contre médiane 20 € sur n=90, Rodea
  9,99 € contre 16,99 € sur n=44)
- Lot négocié de 15 jeux chez yamm3000 (vendeur liquidant sa collection DS/3DS,
  450 annonces) : The Settlers, Adibou (je joue avec les lettres et les nombres,
  j'explore le corps humain), Syberia, Micro Machines V4, My Sims Kingdom,
  Cooking Mama 2, Rooms, Tomb Raider Underworld, Diddy Kong Racing DS, Gormiti,
  Final Fantasy IV, Docteur Lautrec et les Chevaliers Oubliés, Sega 3D Classics
  Collection, Terraria — 213,98 € payés (offre à 200 € acceptée sur listing
  privé "Benglut", port + protection en sus). Chasse menée en repérant
  systématiquement les pièges déjà documentés dans `vinted-hunt` : les jeux
  "blister" de ce vendeur (WarioWare Gold, Story of Seasons, Résident Evil
  Revelations) se sont révélés 2 à 3x plus chers que des exemplaires ouverts
  trouvés ailleurs et ont été écartés du lot ; Another Code retiré car déjà
  possédé, remplacé par Final Fantasy IV (déjà en wishlist). Terraria, en
  revanche, confirmé introuvable ailleurs sur Vinted (deux recherches à vide) :
  gardé au prix demandé faute de référence contraire. Jaquettes récupérées via
  libretro/catalogue local pour 13 des 15 jeux, 2 posées à la main depuis les
  photos d'annonce vérifiées (Cooking Mama 2, Docteur Lautrec)
- Vérification a posteriori du lot demandée par benglut : Sega 3D Classics
  Collection (21,15 € payés contre 10,57-11,20 € relevés sur Vinted, environ
  2x le marché) et le remplacement initialement saisi Dragon Ball Z: Attack of
  the Saiyans (29,60 € contre 11,20-14,35 € relevés, 2-3x) se sont révélés
  surpayés — recommandés sans vérification de cote au moment du swap, erreur
  reconnue. À l'inverse Diddy Kong Racing DS (21,15 € payés contre 42-53 €
  relevés pour un exemplaire complet) et Docteur Lautrec (21,15 € contre une
  étiquette boutique à 39,90 € visible sur la photo d'annonce) se sont révélés
  de bonnes affaires. Leçon : ne jamais recommander un article "plus cher donc
  probablement meilleure valeur" sans relevé Vinted réel, prix affiché et
  valeur ne sont pas corrélés
- Correction d'une erreur de saisie : le remplacement d'Another Code avait été
  discuté en deux temps dans la conversation (Final Fantasy IV proposé en
  premier, puis Dragon Ball Z suggéré comme option plus chère) et c'est
  Dragon Ball Z qui a été saisi en commande alors que benglut avait acheté
  Final Fantasy IV. Repéré par benglut en confrontant la liste réelle de la
  commande Vinted à la base. Corrigé : jeu fictif `Dragon Ball Z: Attack of
  the Saiyans` (DS) supprimé de `games.json`, ligne d'inventaire orpheline
  retirée, `Final Fantasy IV` (déjà en base, wishlist depuis le 13/08) bascule
  en `ordered` et rattaché à la commande. Leçon : dans une négociation menée à
  plusieurs messages, toujours relire le contenu final réel (page de commande
  ou liste confirmée par l'acheteur) avant d'écrire en base, jamais se fier à
  la dernière option discutée en conversation
- Outil de pose manuelle des jaquettes : `pnpm exec tsx scripts/covers/set-cover.ts <gameId> <url> [--force]`
  — indispensable pour les titres qu'aucune source automatique ne couvre (éditions
  physiques absentes de l'eShop, jeux Switch 2, PlayStation dont le dépôt libretro
  ne compte que 67 jaquettes) et pour corriger une illustration erronée
- Dépôts libretro Sony ajoutés à `fetch-covers.ts` (ps1, ps2, ps3, psp) : la base
  contenait ses premiers jeux Sony sans aucune source de jaquette
- Catalogue de référence complet No-Intro pour la recherche, 7 consoles Nintendo
  (GB, GBC, GBA, DS, 3DS, N64, GameCube — 14 907 jeux, 14 884 jaquettes locales 160px) :
  script `scripts/catalog/fetch-catalog.ts` (dédup par titre normalisé, inversion
  d'article, agrégation des régions, reprise auto) → `public/catalog/*.json` +
  `public/catalog-covers/<plateforme>/*.jpg`
- Page `/catalogue` : recherche dans tous les jeux sortis, filtres
  possédé/manquant et région, badge « Possédé » par titre normalisé + alias,
  sélecteur de consoles en cartes illustrées SVG (`src/app/catalogue/page.tsx`,
  `src/components/CatalogClient.tsx`, `src/components/ConsoleIcons.tsx`)
- Estimateur de bonnes affaires : cotes par variante avec boîte (cib) / cartouche
  seule (loose), moteur de verdict 5 niveaux (`src/lib/deal.ts`), commandes
  `add-price --variant`, `deal`, `price-batch` (`scripts/vault/`), export
  `quotes.json`, page `/estimateur` mobile-first avec jaquettes dans les
  suggestions et fiche visuelle du jeu sélectionné (`src/components/DealEstimator.tsx`)
  — 9 tests ajoutés
- Notation des jeux : `qualityTier` S/A/B/C/D et `buyPriority` haute/moyenne/basse
  (`src/lib/schema.ts`), commandes `rate` / `rate-batch`, options
  `--quality/--priority/--wishlist` sur add-game ; 132 jeux notés (consensus
  critique) et cotés loose+CIB (264 observations, source estimation-agent)
- Page `/recommandations` : wishlist priorisée triée par qualité avec cotes —
  23 recommandations d'achat DS/3DS ; badges QualityBadge/PriorityBadge, filtre
  qualité sur la Collection, champs qualité/priorité sur la fiche jeu
- Jaquettes dans les résultats de la page Recherche
- Support EAN : `add-game --ean` (externalIds) + affichage fiche jeu
- Favicon SVG (manette dorée sur fond sombre, assorti au logo) — `src/app/icon.svg`
- Wishlist filtrable par plateforme (boutons consoles + compteurs, priorité et
  qualité affichées, filtre en URL) — `src/components/WishlistClient.tsx`
- 20 recommandations N64/GameCube en wishlist avec qualité, priorité et cotes
  loose/CIB (40 observations) + jaquettes ; couverture jaquettes de collection
  étendue aux 7 consoles — `scripts/covers/fetch-covers.ts`
- Catalogue : bouton « Toutes » (recherche multi-plateformes sur ~15 000 jeux,
  tag plateforme par carte), filtre qualité S-D, case qualité sur CHAQUE jeu
  (lettre connue ou « ? » — jamais inventée), toutes les entrées cliquables
  (fiche si dans la base, sinon carte détaillée en modale) —
  `src/components/CatalogClient.tsx`
- Toutes les consoles dans le filtre de la Collection (compteur par plateforme,
  consoles vides grisées en attente de photos) ; badges qualité dans le Catalogue
  (note exacte pour les jeux de la base + carte curée de ~120 incontournables S/A
  GB/GBC/GBA/N64/GC — `scripts/catalog/quality-map.json`)
- Mini-estimateur intégré à CHAQUE fiche jeu (état + prix → verdict inline,
  `src/components/MiniEstimator.tsx`) ; cotes ajoutées aux 23 recommandations
  (46 observations) — toutes les fiches ont une cote active
- Boutons consoles illustrés pour filtrer la Collection par plateforme
- Entrées du Catalogue cliquables vers la fiche quand le jeu est dans la base
  (badge Wishlist distinct du badge Possédé — bug corrigé) ; lien « voir la
  fiche » sur le jeu sélectionné de l'Estimateur

- Catalogue Nintendo Switch : 3 638 cartouches physiques (base nswdb) + 1 388
  icônes officielles locales (titledb FR/US/GB/JP, matching titleid puis nom),
  icône SVG Joy-Con, 30 incontournables notés — `scripts/catalog/fetch-switch.ts`
- Badge Possédé/Wishlist du catalogue fiabilisé : matching 3 niveaux calculé au
  build (127 possédés + 39 wishlist détectés) — `src/lib/catalog-match.ts`
- Audit photo complet de la collection physique (35 photos) : 94 jeux ajoutés
  (5 DS/3DS, 4 GameCube, 11 SNES, 17 GB/GBC, 20 GBA, 35 Switch, 2 Xbox — bases
  269 jeux / 273 lignes), 22 quantités corrigées (doublons ×2/×3 vérifiés),
  2 wishlist→owned (New Super Mario Bros. DS, Poochy & Yoshi's Woolly World) ;
  export public data/public régénéré
- Wishlist de suivi de séries : 44 entrées ajoutées pour couvrir intégralement
  Professeur Layton (5), Sonic (20 : GBA, GameCube, Switch, 3DS) et Final Fantasy
  (19 : DS, GBA, 3DS, GameCube, Switch, SNES, GB), priorités haute/moyenne/basse
- Couverture complète des jeux notés S sur toutes les plateformes : 24 entrées
  ajoutées (9 SNES, 9 Switch, 3 GBC, 1 N64, 1 DS, 1 3DS) — 102 jeux tier S
  désormais suivis, aucun sans entrée d'inventaire
- Sonic Classic Collection (DS) remis en wishlist après annulation de la commande
  par le vendeur
- Cotes des trois Layton manquants de la série DS/3DS, relevées sur Vinted France
  le 2026-09-07 : L'Appel du Spectre (DS) 15/35/45 €, L'Héritage des Aslantes
  (3DS) 19/45/50 €, Layton vs Phoenix Wright (3DS) 65/85/100 €. Relevés hors
  boîtiers vides, notices, cartouches nues et lots — le filtrage est ce qui
  change tout : une première lecture non filtrée avait sous-estimé l'Appel du
  Spectre d'un facteur 2

- Quatre commandes Vinted enregistrées : les deux Layton manquants achetés au bas
  de la fourchette relevée (Appel du Spectre 15 € chez nonovip94, Héritage des
  Aslantes 18,90 € chez rathalosvg), le lot 5 jeux de loic_schr à 38 € et celui
  de pommtp34 à 35 € — les deux lots expédiés en colis « Petit » comme demandé.
  Sept jeux créés au passage (Beyblade Evolution 3DS, GoldenEye : Au service du
  mal DS, Les Lapins Crétins : La Grosse Bagarre 3DS, LEGO Pirates des Caraïbes
  3DS, Sonic et les Anneaux Secrets Wii, GTA V PS3, The Last of Us PS3)

- Les trois Resident Evil DS/3DS ajoutés en wishlist avec leurs cotes relevées sur
  Vinted France : Deadly Silence (DS) 70/80/100 €, The Mercenaries 3D (3DS)
  12/15/18 €, Revelations (3DS) 12/18/20 €. Le catalogue de référence les listait
  déjà tous les trois, l'inventaire n'en suivait aucun

- `scripts/vinted/releve.js` : relevé de marché Vinted déterministe, à coller dans
  l'onglet authentifié. Classe chaque annonce (complet / accessoire / cartouche nue /
  scellé), interroge les deux ordres de tri et rend n + quartiles. Écrit après qu'un
  comptage tapé à la main a fait envoyer un chiffre faux à une vendeuse, qui l'a
  vérifié et a bloqué le compte. Classifieur gardé par `tests/releve.test.ts`
  (14 titres réels, dont les deux erreurs d'origine)

- Cinq commandes reçues (lot yamm3000 de 15 jeux, Shovel Knight, lots mamablrb,
  lena150285 et gs.satori) et deux commandes Micro Maniacs enregistrées : version PS1
  chez kelevra79, version Game Boy Color chez gameshelfshop — cette dernière signalée
  `loose` et `needs_review`, sa boîte étant une reproduction sur mesure annoncée comme
  telle par le vendeur

- `pnpm vault inspect games|inventory|orders [--match regex] [--status s] [--platform p]` :
  lecture seule et scriptable des trois tables, jointures faites. Remplace les
  `node -e '…'` ad hoc qui interrogeaient la base — chacun était une chaîne unique,
  donc une demande d'autorisation de plus, et du code arbitraire impossible à mettre
  en liste blanche
- Commande Vinted levalentinoy du 2026-09-10 (réf. 22184729183, 25,63 € payés) :
  Resident Evil: Revelations 3DS (bascule wishlist → ordered) et Tekken 3D - Prime
  Edition, ajouté au catalogue de la collection. Contenu lu sur la photo de
  l'annonce, titre et description étant muets. Répartition 50/50 faute de prix
  unitaires ; région à confirmer à la réception. Favoris RE Revelations purgés.
- Commande Vinted geo91330 du 2026-09-13 (réf. 22252929426, 16,78 € payés) : lot de deux
  jeux 3DS à 6 € pièce, offre acceptée à 12 € — Sonic Generations (bascule wishlist →
  ordered) et Super Mario 3D Land, qui est un DOUBLON, cinquième exemplaire en base.
  **Annulée et remboursée le jour même** par benglut (« je me suis trompé, j'ai déjà ces
  jeux »), remplacée par la commande theophilec10 ci-dessous.
- Commande Vinted theophilec10 du 2026-09-13 (réf. 22253050117, 20,43 € payés) : lot de
  trois jeux Sonic à 5 € pièce, offre acceptée à 15 €, colis Grand — Sonic Lost World 3DS
  et Sonic Generations 3DS (tous deux en wishlist), plus Sonic & Sega All-Stars Racing DS,
  troisième exemplaire, boîte française confirmée sur la photo de l'annonce.
- Commande Vinted david4713 du 2026-09-12 (réf. 22185070902, 17,23 € payés) : coffret
  Sonic Origins Plus Switch, affiché 17 €, remise vendeur 15 €, obtenu à 13 € après
  négociation. Bascule wishlist → ordered ; c'est aussi l'une des deux jaquettes
  manquantes de la collection.
- Wishlist étendue (ordre benglut) : Metroid Prime Hunters et Metroid Prime Pinball (DS),
  Metroid Prime: Federation Force (3DS), Metroid Prime 4: Beyond (Switch).
- Réceptions du 12 septembre : kelevra79 (Micro Maniacs PS1) et rathalosvg (Layton et
  l'Héritage des Aslantes).
- Réceptions Vinted du 10-11 septembre : jonathan_lava (lot 4) et paskalig
  (Castlevania ×2) le 10, alexvdnb (Dragon Quest VIII), nonovip94 (Layton Appel du
  Spectre), loic_schr (lot 5) et pommtp34 (lot 5) le 11. levalentinoy expédié le 10.

## Changed
- `LEARNED.md` : checklist « avant d'écrire à un vendeur » remontée en tête de fichier,
  à relire à chaque message et non en début de ronde
- `TIMELINE.md` compacté de 930 à 31 lignes : le journal s'arrêtait au 17 août et était
  pourtant relu intégralement à chaque ronde. Ne restent que les vendeurs à éviter, les
  vendeurs productifs et les pistes ouvertes
- `price-observation/SKILL.md` : la méthode de relevé y est décrite, et la règle
  low = q1 (jamais le minimum, qui est une annonce isolée et non le marché)
- Statut corrigé sur deux commandes marquées expédiées à tort (paskalig, alexvdnb) :
  Vinted n'indique que « Bordereau envoyé au vendeur », le colis n'a pas été déposé
- Filtres persistés dans l'URL (Collection et Catalogue) : deep-link + retour
  arrière sans perdre les sélections — `CollectionExplorer.tsx`, `CatalogClient.tsx`
- Index de recherche publié enrichi (région, qualité) — `scripts/vault/lib/publish.ts`
- Jaquettes du catalogue rangées par plateforme (`public/catalog-covers/<plateforme>/`)

## Fixed
- **Catalogue amiibo : images, exhaustivité, noms français, figurines séparées des cartes**
  (retour de benglut, 14/10 : « incomplet, mauvaises images »). Images : les 950 images
  d'AmiiboAPI répondent toutes (aucune 404, aucun doublon), mais 9 figurines ont un fond
  opaque noir ou vert (Mio, Noah, Pasquale/Angie/Raimi de 2023, Ganondorf et Zelda
  Tears of the Kingdom, Byleth, bracelet Power-Up doré), 2 sont des WebP servis en
  `.png`, et le tout passait par wsrv.nl puis raw.githubusercontent.com à chaque
  affichage. Désormais copie locale de chaque image (`public/catalog-covers/amiibo/`,
  957 JPEG de 400 px, 17 Ko en moyenne, 16,8 Mo, servis par GitHub Pages comme les
  autres consoles) : figurine posée sur un fond gris très clair uni (identique en thème
  clair et sombre), cartes simplement aplaties ; images défectueuses remplacées par les
  photos officielles nintendo.com (fond de studio retiré). `u` pointe vers la copie
  locale : plus de dépendance à AmiiboAPI à l'affichage. Exhaustivité : comparaison avec
  la gamme officielle nintendo.com (264 figurines) et l'index Nintendo Europe FR
  (257 fiches) : AmiiboAPI est à jour pour tout ce qui est sorti ; ajout des 9 amiibo
  annoncés qu'il n'a pas encore (Kirby Épée et Dragoon, DaDiDou Noir et Hydra — 12/11/2026 ;
  Samus, Samus combinaison Metroid, Statue Chozo — Metroid Ravenous, 28/01/2027 ; Link
  enfant et Zelda enfant — Ocarina of Time, 2027 ; Mega Man et Proto Man — Mega Man:
  Dual Override, 2027, sans visuel officiel individuel) avec leurs jeux compatibles.
  Noms : 130 noms français officiels (relevés sur l'index Nintendo Europe, fiches EN/FR
  jointes) — Villageois, Marie, Roi DaDiDou, Harmonie, Ayo/Oly, Link loup… — le nom
  anglais reste un alias de recherche et de rapprochement avec la base (les amiibo déjà
  enregistrés sous leur titre anglais restent reconnus) ; libellés de série en français ;
  homonymes départagés par série, type puis vague (cartes Street Fighter 6). Le tout dans
  la curation versionnée `scripts/catalog/amiibo-extras.json` (`names`, `series`,
  `images`, `add`), fusionnée par `scripts/catalog/fetch-amiibo.ts` (qui signale les
  entrées devenues inutiles ; `--refresh-curated` régénère les images curées).
  Catalogue : puces de type avec compteurs — Figurines (par défaut), Cartes, Autres
  (laine, bracelets, blocs), Tous — persistées dans l'URL (`&type=figurine`) ; en
  « Tous », figurines puis autres puis cartes ; liste des séries limitée au type affiché ;
  recherche sur le nom anglais et la série (« metroid » trouve Sylux) ; « à venir » sous
  les amiibo annoncés ; bouton « Afficher plus » au-delà de 200 cartes. Page Amiibo :
  mêmes puces dès que la collection mélange figurines et cartes. Fiche : type, série,
  date de sortie (ou prévue). Fichiers : `src/lib/amiibo.ts` (`displayTitles`,
  `AMIIBO_TYPE_GROUPS`, `entryKeys`, `isUpcoming`…), `src/lib/catalog-match.ts` (alias
  `a`), `CatalogView.tsx`, `CatalogEntryPanel.tsx`, `AmiiboView.tsx`, `AmiiboCompat.tsx`,
  `tests/amiibo.test.ts` (titres, types, alias, cohérence du catalogue publié).
- **Revue de l'interface en ligne, clic par clic** (retour de benglut : « on ne peut
  pas cliquer sur Switch 2 dans le catalogue ») :
  - consoles du catalogue coupées après « Switch » (Switch digital et Switch 2
    inaccessibles, rangée sans barre de défilement) : la rangée passe à la ligne dès
    la tablette, et la rangée de puces partagée (`ChipRow`, Collection, Wishlist) aussi ;
  - premier clic perdu juste après la fermeture d'une fiche : le voile du panneau
    laissait encore les clics pendant l'animation (`SidePanel.tsx`) ;
  - « Payé » vide pour les jeux achetés par commande : le prix est maintenant lu dans
    la ligne de commande quand l'exemplaire n'en porte pas (`orderPrices`, `paidFor`
    et `GameRow.paid` dans `src/lib/stats.ts`), fiche jeu, liste de la collection et
    statistiques comprises ;
  - recherche ⌘K trop large (« persona » remontait Sonic Superstars) : le fuzzy ne
    complète plus qu'avec des quasi-homonymes quand des titres contiennent les mots,
    et le dernier mot en cours de frappe suffit (« perso ») (`src/lib/fuzzy.ts`).
- **Jaquette de Xenoblade Chronicles 3 (Switch)** : la fiche montrait la jaquette de
  l'édition Switch 2, l'eShop rangeant les « Nintendo Switch 2 Edition » aussi en
  Switch dématérialisé. Le rapprochement par mots ne rattache plus une édition Switch 2
  à un jeu qui n'en est pas une (`src/lib/catalog-match.ts`), ni pour les jaquettes
  (`scripts/covers/build-sources.ts`) ni pour les pastilles du catalogue.
- **Historique lisible et cliquable** : les identifiants techniques (`order_…`,
  `inv_…`, `game_…`), les dates ISO et les transitions de statut anglaises sont traduits
  en clair à l'affichage (« Commande Vinted chez chriss-reims reçue le 12/10/2026 ») ;
  une ligne de commande ouvre le jeu qu'elle contient (`src/lib/activity.ts`,
  `ActivityList.tsx`, test `tests/activity.test.ts`).
- **Catalogue** : un jeu absent de la base s'ajoute directement à la collection
  (« Je l'ai : ajouter à ma collection »), plus seulement à la wishlist
  (`CatalogEntryPanel.tsx`, `createGame(game, "wishlist" | "owned" | null)`) ; les
  pastilles tier, boîte et état sont posées sur la jaquette, le texte dessous se limite
  au titre et à la console (`CatalogView.tsx`). Tests `tests/fuzzy.test.ts`,
  `tests/stats.test.ts`, parcours `e2e/journeys.spec.ts`.
- **Identifiants en double dans la base** (révélés par la clé primaire D1) :
  deux lignes remboursées réutilisaient l'id d'une ligne possédée
  (`inv_3ds_luigi-s-mansion-2`, `inv_switch_super-mario-3d-all-stars-3`),
  renommées `-3` et `-2` avec leurs commandes ; deux relevés de prix Oracle of
  Seasons partageaient l'id de ceux d'Oracle of Ages (suffixe `-seasons`). Cause
  côté CLI : le suffixe « nombre d'exemplaires + 1 » pouvait retomber sur un id
  pris (`luigi-s-mansion` + `-2`) ; `freeInventoryId` prend désormais le premier
  id libre, et `validate` signale tout id en double (`scripts/vault/lib/store.ts`)
- **27 jeux livrés étaient comptés hors collection.** `deliver-order` ne mettait à jour
  que le statut de l'entrée d'inventaire, jamais sa quantité : une entrée créée depuis
  la wishlist (quantité 0) restait à 0 une fois le jeu physiquement reçu. Touchait
  Majora's Mask 3D, Ocarina of Time, Super Mario 64, Metroid Prime 1 et 2, Fire Emblem
  Awakening, Golden Sun, quatre Final Fantasy Switch et vingt autres. La quantité est
  désormais reprise de la ligne de commande, `validate` refuse un exemplaire
  livré/possédé à quantité 0, et deux tests d'intégration gardent les deux comportements
  — `scripts/vault/index.ts`, `scripts/vault/lib/store.ts`, `tests/cli.test.ts`
- Jaquette Final Fantasy IX (Switch) : l'icône carrée de l'eShop remplacée par la
  vraie jaquette de l'édition physique, sur signalement de benglut
- Jaquettes Switch : le script prenait le premier résultat de recherche eShop quand
  aucun titre ne correspondait exactement, posant la jaquette d'un autre jeu
  (Légendes Pokémon : Arceus portait celle de « Drift Legends », NBA 2K23 celle de
  « NBA BOUNCE »). Correspondance désormais stricte sur l'un des titres connus du
  jeu, sinon aucune jaquette (`scripts/covers/fetch-switch-boxart.ts`)
- Jaquettes Switch : rejet des assets issus d'une autre console — Hollow Knight
  portait `SQ_WiiUDS_…`, l'illustration Wii U
- Jaquettes Switch : préférence explicite au packshot de boîte sur l'icône carrée
  du menu console lorsque les deux fiches eShop existent — 80 jaquettes sur 86 sont
  désormais de vraies boîtes, contre 35 auparavant
- Alias eShop officiels ajoutés pour 7 jeux dont le titre de la base diffère du
  titre catalogue (Pat' Patrouille ×3, Mario + The Lapins Crétins, Tomb Raider
  I-III et IV-VI Remastered, Légendes Pokémon : Arceus)
- Couverture jaquettes de la collection portée à 100 % des jeux (402/402) : les
  10 manquantes récupérées — 2 en 3DS via libretro, 4 en Switch via les packshots
  FR de l'API eShop (`fetch-switch-boxart.ts`), et 4 sans source automatisée
  (Ori: The Collection, Destiny, Star Ocean: The Last Hope, Majesco's Rec Room
  Challenge) posées à la main au format du repo (400 px, JPEG 78). Les 6 entrées
  restantes sans image sont des `kind: hardware`, pas des jeux
- Suite de tests : `hookTimeout` 60 s et `testTimeout` 30 s dans
  `vitest.config.ts` — les hooks de `cli.test.ts` et `publish.test.ts` lancent
  `pnpm exec tsx` dont le cold start dépasse les 10 s par défaut, ce qui faisait
  échouer deux suites sur huit sans qu'aucune assertion ne tombe
- Prix d'achat de Super Mario 3D All-Stars corrigé : le lot à 48,05 € contenait
  quatre articles textile en plus du jeu, celui-ci reçoit 41,07 € au prorata des
  valeurs affichées au lieu du total
- Statuts de trois commandes ramenés à `ordered` : « bordereau envoyé au vendeur »
  chez Vinted signifie que l'étiquette est éditée, pas que le colis est parti
- `update-order --status` : rectifier un statut lu trop vite chez le marchand, les
  commandes n'allant sinon que vers l'avant
- Jaquettes du catalogue : fallback sur les variantes régionales quand le fichier
  libretro préféré est corrompu (pointeur LFS) — 103 échecs N64/GC/GBA réduits à 21
  (`scripts/catalog/fetch-catalog.ts`)
- Serveur statique local : `/collection?x=y` sans slash final renvoyait 404
  (`scripts/serve-out.mjs`) — liens de la page Plateformes réparés
- e2e adaptés : les boutons de filtre sont légitimes, l'invariant lecture seule
  vérifie désormais l'absence de formulaires et de contrôles d'édition
- La Collection n'affiche plus les jeux uniquement en wishlist — ils vivent
  sur les pages Wishlist/Recommandations (`src/app/collection/page.tsx`)

- Jaquettes manquantes récupérées : fallback CDN thumbnails.libretro.com pour les
  pointeurs LFS corrompus (21→1 sur le catalogue), collection à 100 % (175/175 —
  alias wishlist réparés après un bug d'expansion zsh, « Bien-être du visage »
  retrouvé dans le repo DSi, « Mission Safari » identifié = Go, Diego! Safari
  Rescue), Switch 1 404 icônes via 12 régions titledb

## Removed
- **Site public de la collection** (GitHub Pages) et pages fusionnées dans la
  refonte : Recherche (→ recherche globale ⌘K), Doublons, Valeur, Plateformes
  (→ Statistiques et filtres de la collection), Recommandations (→ Wishlist),
  Gestion (→ panneau du jeu et Commandes), les 602 pages statiques `/jeu/<id>`
  (→ `/jeu/?id=`), `src/lib/data.ts` (lecture de l'export public au build) et les
  anciens composants (`CollectionExplorer`, `WishlistClient`, `OrdersClient`,
  `OrderDrawer`, `SearchClient`, `GameDrawer`, `GameCard`, `ui.tsx`)
- Enrichissement post-audit mobile (inventaire du téléphone intact) : 94 jeux
  notés S-D + alias EN + 188 cotes loose/CIB ; jaquettes de collection 266/269
  (SNES/X360 ajoutés à fetch-covers, conversion sips validée par URL — les
  pointeurs LFS passent au CDN, 4 PNG corrompus réparés) ; catalogue Switch
  re-parsé (noms nswdb nettoyés : rev/kiosk/bilingues) → 3 470 jeux uniques,
  2 690 icônes ; 6 jaquettes Switch récupérées une à une via titledb/copies
- Recherche : les correspondances exactes par mots entiers passent devant le
  fuzzy (« pokemon rouge » → Version Rouge en 1er) — `src/lib/fuzzy.ts` partagé
  Recherche + Estimateur, suffixes plateforme étendus (gb/gbc/n64/gamecube/snes),
  4 tests ajoutés
- Commande `update-order` : total/port/protection/vendeur/référence + répartition
  des prix par item (met à jour order.items et purchasePrice de l'inventaire),
  arrondi centimes — `scripts/vault/index.ts`

## Changed (v2 modèle ERP)
- Statuts simplifiés : `shipped`→`fulfilled`, `received`→`delivered` (commandes et
  inventaire), dates `fulfilledAt`/`deliveredAt` + nouveau champ
  `estimatedDeliveryAt` (livraison annoncée, sortie des notes) — commandes CLI
  `fulfill-order` / `deliver-order` avec `--eta` (anciens noms conservés en alias)
- Modèle ERP « 1 article = 1 entrée de stock » : `quantity` limité à 0|1, les 29
  exemplaires en quantité multiple éclatés en entrées individuelles (280→309),
  chacune avec ses propres données d'achat ; `add-inventory` crée désormais une
  nouvelle entrée au lieu de refuser, `set-status --quantity 2` est rejeté
  (`scripts/seed/migrate-erp.ts`, `src/lib/schema.ts`, `scripts/vault/index.ts`)
- Page Commandes : dates d'expédition et livraison estimée affichées

## Changed (refonte UI)
- Interface repensée autour des jaquettes : composant `GameCard` poster (ratio 3/4,
  survol avec élévation et zoom, badges qualité/statut/plateforme superposés) et
  `GameGrid` responsive 2→6 colonnes — Collection (avec bascule Grille/Liste),
  Wishlist et Recommandations (`src/components/GameCard.tsx`)
- Fiche jeu immersive : bandeau plein écran avec jaquette floutée en fond,
  grande jaquette nette, titre en dégradé et badges (`src/app/jeu/[id]/page.tsx`)
- Thème plus contrasté (fond profond, halo d'accent, ombres portées) et
  `src/lib/labels.ts` (module pur) pour partager les libellés côté client
- Sélecteur de consoles : les plateformes vides sont repliées derrière un bouton
- Panneau latéral (`src/components/GameDrawer.tsx`) : un clic sur une carte fait
  glisser la fiche depuis la droite sans quitter la page (filtres conservés,
  Échap/clic extérieur pour fermer, ctrl/cmd-clic garde la navigation classique) ;
  branché sur Collection, Wishlist et Recommandations
- Recommandations groupées par console (compteurs de priorité par section)
- Panneau latéral = fiche complète : jaquette en grand format centrée (titre en
  dessous, rien à côté), exemplaires, cotes + mini-estimateur, commandes liées,
  métadonnées du jeu, alias et EAN ; plus de voile sombre — la grille reste
  visible et cliquable pour enchaîner d'une jaquette à l'autre
- Page Commandes : jaquettes des jeux de chaque commande (grille compacte) et
  panneau latéral disponible, total et dates en en-tête
- Icônes de navigation dessinées en composants React inline (12 icônes, style
  Lucide MIT) — aucune dépendance ni fichier externe, couleur héritée du thème
- Dashboard refait en tableau de bord : 4 tuiles cliquables (jeux possédés,
  valeur estimée vs dépensé, en transit, wishlist), commandes en attente avec
  livraison estimée, « à chasser en priorité » et « pièces les plus valorisées »
  en jaquettes, répartition par plateforme en barres, bloc « à faire »
  (à vérifier / doublons / sans cote / estimateur), derniers arrivés, historique
- Commandes : prix par article et total (le prix d'un article inclut sa part de
  port et de frais — garde-fou d'intégrité dans `store.ts`, publication des prix
  activée dans publish.config.json), badge de statut retiré des jaquettes
- Catalogue en grille de posters (mêmes grandes jaquettes que la Collection),
  badges qualité/possession superposés — `src/components/CatalogClient.tsx`
- Abréviations de collectionneurs reconnues dans les recherches (`src/lib/abbreviations.ts`) :
  « DQM 2 » trouve Dragon Quest Monsters Joker 2, « BOTW », « FFTA », « NSMB »,
  « SMT »… — actif sur le Catalogue et la Recherche, 1 test ajouté
- Skill `vinted-sync` : synchronisation des commandes via l'API JSON interne de
  Vinted depuis un onglet Chrome authentifié (7× moins de tokens qu'une capture,
  et seule méthode qui révèle le contenu réel des lots) ; limites explicites —
  jamais d'achat ni d'offre, l'engagement financier reste humain
  (`.agents/skills/vinted-sync/SKILL.md`, référencé dans CLAUDE.md et AGENTS.md)
- Commandes resynchronisées sur les totaux Vinted réels (port et frais inclus) :
  Kirby 30,10→33,89, Golden Sun 32,20→35,19, lot gabrieltrichard69 24,85→28,63,
  lot val215121 réparti au prorata des prix réels (Valkyrie 52,85…) ; 2 commandes
  manquantes ajoutées (Mario 3D All-Stars ×2 : ltim13560 56,19 et loulou280208 48,05)
- Vraies jaquettes de boîte Switch (packshots FR de l'eShop européen) au lieu des
  icônes carrées du menu console — `scripts/covers/fetch-switch-boxart.ts`
  (filtre `system_type:nintendoswitch` : sans lui, la version 3DS d'un même titre
  gagnait) ; 37/37 récupérées
- `scripts/covers/sync-from-catalog.ts` : complète les jaquettes manquantes depuis
  le catalogue déjà téléchargé, à lancer après tout `add-game`
- Panneau latéral : un badge par statut distinct avec compteur (fini les doublons
  « Wishlist Wishlist »), exemplaires annulés/remboursés sortis du stock affiché
  et résumés en une ligne, chaque exemplaire renvoie vers sa commande d'origine
- Carte poster : quantité déplacée en haut à droite (elle masquait la jaquette),
  et elle ne compte plus les exemplaires annulés
- Catalogue Nintendo Switch et Switch 2 depuis l'API de l'eShop européen :
  19 398 titres en français avec vraies jaquettes de boîte (19 396 images locales
  160px), remplace la base nswdb et ses icônes carrées —
  `scripts/catalog/fetch-eshop-catalog.ts`
- Sorties en boîte et dématérialisées séparées en catalogues distincts pour la
  Switch : 1 396 jeux vendus en boîte d'un côté, 17 502 exclusivités
  dématérialisées de l'autre (icône SVG dédiée, code « SW DIGITAL » sur la
  jaquette) ; l'eShop ne renseignant pas ce critère pour la Switch 2, ses
  500 titres restent réunis plutôt que d'inventer un découpage
- Switch 2 comme console à part entière (icône SVG, plateforme `switch2` dans le
  seed de référence) ; le Catalogue compte 10 sélecteurs
- Badge Possédé/Wishlist confronté aux deux catalogues d'une même console : un
  jeu acheté en import reste reconnu même si l'eShop FR le dit dématérialisé
  (36 des 37 jeux Switch de la base reliés) — `src/lib/catalog-match.ts`
- Catalogue : le panneau latéral remplace la mini-fenêtre — clic sur n'importe
  quel jeu, exactement la fiche de la Collection quand le titre est dans la base
  (exemplaires, cotes, estimateur, lien pleine page), fiche catalogue simplifiée
  sinon ; la navigation dans la grille reste possible panneau ouvert
  (`src/app/catalogue/page.tsx`, `src/components/CatalogClient.tsx`,
  `src/components/GameDrawer.tsx`)
- Panneau latéral à structure fixe : Exemplaire, Cotes, Commandes et Fiche du jeu
  sont toujours affichés, avec « — » ou une ligne d'explication quand la donnée
  manque, au lieu de sections qui disparaissaient d'un jeu à l'autre
- Cotes de marché réelles pour 260 jeux (GB, GBC, GBA, DS, 3DS, N64, GameCube,
  Switch) : relevés PAL de PriceCharting convertis en euros, fourchette
  basse/médiane/haute calculée sur les quantiles des 24 derniers mois d'historique
  du site plutôt que sur une amplitude arbitraire — 520 observations, source
  `pricecharting-pal` ; remplace les estimations de l'agent d'estimation
- Panneau latéral : bloc « Ailleurs » avec une recherche Vinted pré-remplie
  (titre + console, ponctuation retirée) et un lien vers la fiche MobyGames
  (titre anglais pris dans les alias, la base étant anglophone)
- Skill `vinted-hunt` : ronde Vinted autonome (commandes → base, messagerie,
  chasse aux lots, likes, négociation) — plafonds d'offre, interdit sur le paiement,
  contrôle de la version française (code produit `-FRA`, langue du jeu, état sur
  photo). Rédigé en anglais pour le coût de relecture, messages vendeurs en français.
  Trois fichiers : la règle (`SKILL.md`), le brouillon de leçons (`LEARNED.md`,
  promu dans la règle après trois occurrences) et la mémoire des actions
  (`TIMELINE.md`, lue en début de ronde pour ne pas refaire deux fois le même
  travail). L'économie de tokens fait partie du travail : expériences mesurées,
  résultats consignés, et toute promotion réécrit au lieu d'ajouter
- Wishlist étendue aux incontournables absents de la collection : 19 titres notés S
  ajoutés en priorité haute (Pokémon Game Boy et GBA, Zelda Oracle et Minish Cap,
  Metroid Fusion et Zero Mission, Banjo-Kazooie, Conker, Perfect Dark, Paper Mario
  La Porte Millénaire, Twilight Princess…) — la base passe à 300 jeux, 56 en wishlist
- `remove-inventory` : supprimer une ligne d'inventaire erronée, avec refus par défaut
  si elle est rattachée à une commande ou déjà possédée (`--force` pour outrepasser)
- Vue Commandes : bandeau de synthèse des commandes non reçues — nombre, valeur
  immobilisée, articles attendus, et répartition expédiées / encore chez le vendeur
- Dashboard : la tuile « En transit » affiche désormais la valeur immobilisée plutôt
  qu'un simple compte, et le bloc des commandes en attente rappelle le total et les
  dates de commande et d'expédition
- Tactique du lot d'appoint documentée dans le skill : la remise vendeur portant sur
  tout le panier, ajouter quelques articles à 1-3 € franchit le palier et fait
  baisser le jeu visé — avec le test « remise gagnée > coût de l'appoint » et
  l'obligation de ne compter que la quote-part du jeu dans la base
- Wishlist : ajout de `Super Mario Galaxy + Super Mario Galaxy 2` (Switch) ; cotes
  PriceCharting PAL relevées pour Luigi's Mansion 3 (CIB 24,97 € / loose 21,53 €)
  et Super Mario Odyssey (CIB 27,12 € / loose 25,62 €)
- Skill `vinted-hunt` : la pose d'un favori passe par le clic DOM sur la grille
  catalogue, jamais par l'API — `user_favourites/toggle` répond « Ok » mais ne sait
  que retirer. Piège de filtrage documenté : le `title` d'une carte contient le
  suffixe « … € protection incluse », qui faisait rejeter des annonces valides
- Commande Vinted du 11 août enregistrée : lot Kid Icarus Uprising + Pokémon Soleil
  chez lucietesolat, 32,83 € tout compris, réparti au prorata des prix affichés ;
  référence de transaction Vinted renseignée pour lever l'ambiguïté d'appariement
- Un achat validé sort le jeu des listes d'achat : Recommandations, Wishlist, compteur
  du tableau de bord et badge du catalogue partagent désormais une seule règle
  (`stillWanted` dans `src/lib/data.ts`) — une ligne wishlist résiduelle ne suffit plus
  à faire réapparaître un jeu déjà commandé ou possédé. Il n'y revient que si la
  commande tombe (annulée, remboursée) et qu'il ne reste aucun exemplaire en stock.
  Règle verrouillée par `tests/still-wanted.test.ts`
- Historique Vinted repris en entier : 118 transactions relues (contre la seule première
  page jusqu'ici), 31 depuis juillet 2026. Cinq commandes livrées manquaient à la base et
  ont été rattachées aux exemplaires déjà en stock (palaz000, xaurelienx, maelys94436),
  deux réceptions enregistrées (gabrieltrichard69, val215121), et quatre commandes en
  cours saisies avec leurs dix jeux créés (sylloup1234, boog84, emarine83, freddylct)
- Complétude partielle posée là où le vendeur annonce « sans notice » : les trois Sonic DS
  d'emarine83 et le lot GameCube de freddylct
- Toute commande d'une place de marché porte désormais sa référence de transaction :
  11 références rétro-remplies sur les commandes existantes, et `check-drift` échoue
  si une commande marketplace n'en a pas. La réconciliation se fait par identifiant seul,
  sans repasser par vendeur + date + montant
- Vue Commandes : panneau latéral dédié à la commande — cliquer une carte ouvre le suivi
  daté (commandée, expédiée, reçue, annulée, remboursée, livraison estimée), la liste des
  articles achetés avec le prix de chacun, la source, la somme des lignes confrontée au
  total payé, et l'identifiant interne. Les jaquettes gardent leur propre panneau jeu
- Vue Commandes : filtres « Toutes / En cours / Terminées / Annulées » avec compteurs
- Jaquettes : 274 → 380 sur 383 jeux. Récupération libretro relancée après ajout des
  alias anglais manquants (Star Wing → Star Fox, Kirby : Au fil de la grande aventure →
  Kirby's Extra Epic Yarn, Another Code : Mémoires Doubles → Two Memories, les deux
  Layton, Sonic Boom : Feu & Glace), et packshots eShop pour les 28 jeux Switch.
  Restent 3 jeux hors catalogue libretro : un GBA obscur et deux titres Xbox
- Le matériel entre dans la collection : un type d'entrée `game | hardware` sur le jeu
  (défaut `game`, rien ne change pour l'existant). Consoles et accessoires partagent
  l'inventaire et les commandes — donc l'historique d'achat et les montants restent
  d'un bloc — mais sont exclus du compteur « jeux possédés », de la valeur estimée et
  du décompte par plateforme. Tuile « Matériel » au tableau de bord,
  `add-game --kind hardware` à la CLI, garde-fou dans `check-drift`,
  règle verrouillée par `tests/hardware.test.ts`
- Quatre consoles saisies avec leurs commandes : Nintendo 2DS (73,59 €), 3DS XL édition
  Animal Crossing (154,24 €), 3DS XL rouge et lot Wii 2 manettes (217,24 € ensemble)
- Achat Amazon enregistré : Super Mario Galaxy + Galaxy 2 (Switch), 51,49 €
- Jaquettes : dépôt libretro Wii ajouté au script, plus les alias anglais manquants
  (Rayman contre les Lapins Crétins → Raving Rabbids, Lapin Malin → Reader Rabbit).
  392 jaquettes pour 396 jeux ; les 3 restants sont hors catalogue libretro
- Référence de transaction fabriquée automatiquement quand la place de marché n'en
  fournit pas (remise en main propre, vente de particulier) : `add-order` génère
  `<CODE>-<horodatage base 36>-<aléa 16 bits>`, ex. `LBC-msxtezmk-4f58` — unique,
  trié chronologiquement, non devinable. Codes figés VNT/LBC/EBY/AMZ plutôt qu'une
  troncature du nom. Le garde-fou `check-drift` ne peut donc plus être contourné
  par une chaîne descriptive bricolée à la main (`scripts/vault/index.ts`)
- Cotes matériel relevées : 3DS XL édition Animal Crossing (loose 221,56 € / CIB
  355,06 €, PriceCharting PAL), et pour les modèles sans fiche PAL — 3DS XL rouge,
  2DS, pack Wii, New 3DS noire — médianes des annonces Vinted actives, référence
  plus honnête pour un achat d'occasion entre particuliers
- Monster Hunter 4 Ultimate (3DS) et Rabbids 3D ajoutés avec leurs cotes
- Lot Leboncoin en main propre saisi : New Nintendo 3DS noire + 4 jeux pour 160 €,
  répartis au prorata des cotes (console 144,41 €, les 4 jeux 15,59 € ensemble)
- Super Mario Galaxy + Galaxy 2 (Switch) reçu
- La Collection ne montre plus que des exemplaires réels : un jeu dont les seules lignes
  sont annulées ou remboursées reste dans l'historique des commandes mais n'entre plus
  dans la collection (`inCollection` dans `src/lib/data.ts`, testé). Repéré par benglut
  sur Luigi's Mansion 3, présent alors que ses deux lots benj33290 avaient été remboursés

## Changed
- Dépendances mises à jour (8 PR Dependabot regroupées et validées en local avant
  fusion) : zod 3.25→4.4.3, vitest 3.2→4.1.10, @types/node 22→26.1.2, et les actions
  GitHub checkout v4→v7, setup-node v4→v7, codeql-action v3→v4,
  upload-pages-artifact v3→v5, deploy-pages v4→v5. Zod 4 vérifié au-delà de la CI :
  `pnpm vault validate` passe sur les 427 jeux réels du dépôt privé, ce que la CI
  ne teste pas
- TypeScript 5.9 → 6.0.3. TS 6 refuse les imports à effet de bord sans déclaration
  (TS2882 sur `import "./globals.css"` dans `src/app/layout.tsx`) : ajout de
  `src/globals.d.ts` qui déclare `*.css`, Next gérant lui-même ces imports au build

## Changed (session du 22-23 août)
- Notation complète : les 100 jeux sans `qualityTier` notés (112 S, 86 A, 100 B,
  94 C, 30 D) — plus aucune entrée sans rang, les filtres qualité de la Collection,
  de la Wishlist et du Catalogue redeviennent fiables
- Plateforme `switch2` ajoutée aux données : elle était définie dans
  `scripts/seed/generate-seed.ts` mais n'avait jamais été appliquée à
  `platforms.json`, donc aucun jeu Switch 2 ne pouvait être saisi
- Séries complétées en wishlist avec cotes et jaquettes : Spyro (15 entrées),
  Kingdom Hearts (5), plus Rabbids 3D, Crash of the Titans, Monster Hunter 4
  Ultimate, Super Mario RPG, Mario vs. Donkey Kong, Tropical Freeze,
  L'Épopée Fraternelle, Origami King, Tomb Raider I-III et IV-VI, Soul Reaver,
  Rayman Legends Definitive Edition
- Cotes recalées sur le marché Vinted réel là où PriceCharting s'écartait trop du
  marché français : Ghost Trick 63,69 €, Majora's Mask 3D 63,70 €, Ocarina of Time
  N64 47,94 €, Super Mario 64 N64 26,95 €, Super Mario Bros. Wonder 37,45 €,
  New 3DS/2DS XL et pack Wii. La cote PriceCharting reste utile comme plancher,
  pas comme référence
- Jaquettes : 100 % des jeux couverts, seules les 6 entrées matériel restent sans
  illustration (aucun catalogue ne couvre les consoles)

## Fixed (session du 2 septembre, sync Vinted/Amazon)
- Quatre commandes repassées de `fulfilled` à `ordered` : jonathan-lava (Might &
  Magic Clash of Heroes + lot Layton/Mario Sports, 64,90 €), lena150285 (lot 5
  jeux, 25,48 €), paskalig (lot 2 Castlevania, 40,39 €) et tigrou35 (Code Name
  S.T.E.A.M., 5,80 €) — toutes lues chez Vinted comme « bordereau envoyé au
  vendeur » (étiquette éditée) et non comme une expédition réelle, même confusion
  que celle déjà corrigée pour trois autres commandes le mois dernier
- Vérification croisée Vinted (77 commandes, my_orders pages 1-2) et Amazon
  (compte Atome3D, filtre « payées par vous ») : aucune commande manquante côté
  jeux, seuls des achats d'accessoires tablette (hors périmètre) apparaissaient
  non suivis. Zelda Spirit Tracks (21596967747) toujours en statut « retournée
  à l'expéditeur » sans remboursement, aucune option de litige exposée par l'API
  transactions (`available_actions`) ; Phantom Hourglass US (21596812970)
  toujours en retour initié
- Deuxième passage le même jour : 3 commandes Vinted réellement expédiées entre
  temps (lena150285, jonathan-lava, tigrou35 : ordered → fulfilled) et 3
  livraisons confirmées (lot cecile199463, Super Mario RPG, lot 21809011170 →
  delivered) ; GTA Trilogy Switch livré côté Amazon → delivered
- Jaquettes manquantes complétées à la demande (vérification Amazon pour les
  éditions ambiguës) : Dragon Ball: The Breakers — Special Edition (édition
  « code en boîte » confirmée par la fiche produit, correspond aux notes
  d'inventaire), Ori: The Collection, NBA 2K23 (édition code en boîte,
  correspondance vérifiée après le précédent bug de mauvaise jaquette sur ce
  jeu), Le Monde de Narnia DS chapitre 1 (titre FR exact), Bratz : Le Film
  (alias « Bratz The Movie » retrouvé), Dead Space 2 et Call of Duty: Modern
  Warfare 3 (PS3, éditions standard PEGI confirmées par le prix d'achat bas),
  Forza Motorsport 4 (Xbox 360 — premier essai NTSC/ESRB rejeté, remplacé par
  la bonne édition PAL). Hollow Knight récupéré automatiquement via
  `sync-from-catalog.ts`. Super Teacher: The Crazy School (DS) reste sans
  jaquette, introuvable sur Amazon (titre budget obscur) — laissé vide plutôt
  que risquer une mauvaise correspondance
