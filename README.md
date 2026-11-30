<div align="center">

# 🏄 FT Surfboards — Configurateur & catalogue technique de planches de surf

**Rendre lisible, comparable et commandable un produit artisanal aux dizaines de paramètres techniques.**

![React](https://img.shields.io/badge/React_18-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?logo=redux&logoColor=white)
![Symfony](https://img.shields.io/badge/Symfony_6-000000?logo=symfony&logoColor=white)
![API Platform](https://img.shields.io/badge/API_Platform_3-38A9B4?logo=api&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white)

</div>

> ℹ️ Ce dépôt est une **vitrine** : il ne contient pas le code source (dépôts privés), mais présente le problème métier, l'architecture et la logique de la solution.

<!-- 📸 À COMPLÉTER : capture d'écran "hero" (page d'accueil ou fiche planche en desktop) -->
<!-- ![Aperçu](docs/images/hero.png) -->
> 📸 **[IMAGE À AJOUTER]** — `docs/images/hero.png` : capture de la page d'accueil ou d'une fiche planche (desktop, plein écran).

---

## Sommaire

1. [Le « Quoi » — le problème métier](#1-le--quoi---le-problème-métier)
2. [Le « Comment » — architecture](#2-le--comment---architecture)
3. [La logique métier en détail](#3-la-logique-métier-en-détail)
4. [Le visuel — la fonctionnalité en action](#4-le-visuel---la-fonctionnalité-en-action)
5. [Qualité, sécurité & production](#5-qualité-sécurité--production)
6. [Stack technique](#6-stack-technique)

---

## 1. Le « Quoi » — le problème métier

Une planche de surf n'est pas un produit « taille unique ». Son comportement dans la vague dépend d'une **combinaison de paramètres techniques** que la plupart des clients ne savent pas lire :

| Famille | Paramètres |
|---|---|
| **Dimensions** | longueur (pieds/pouces), largeur, épaisseur, **volume (L)** — plusieurs déclinaisons par modèle |
| **Outline** | forme du nose, forme du tail, épaisseur des rails |
| **Rocker** | courbure d'entrée / de sortie, style *staged* ou *continuous* |
| **Bottom** | succession de concaves (single, double, vee, channel, spoon…) le long de la planche |
| **Ailerons** | système (FCS, Futures…) et configuration (thruster, quad…) |
| **Profil d'usage** | niveau du surfeur, type de vague, taille de vague min/max |

### Les problèmes rencontrés par le shaper

- 🔤 **Fiches produit illisibles** : des listes de termes techniques (« vee to double concave », « staged rocker ») qui ne parlent qu'aux initiés.
- ⚖️ **Comparaison impossible** : choisir entre deux modèles demandait d'ouvrir deux onglets et de tout comparer à la main.
- 📝 **Commandes sur-mesure désorganisées** : les demandes de shape custom arrivaient par mail/téléphone, incomplètes, sans format standard.
- 🌍 **Clientèle internationale** (Portugal) : le contenu devait exister en anglais et en portugais.

### La solution

Une application web complète qui :

1. **Traduit les données techniques en visuels** — schéma du bottom dessiné proportionnellement, profil de rocker, radar de performances, jauges de forme.
2. **Permet de filtrer et comparer** les planches selon le profil du surfeur (niveau, vague, volume…), avec une comparaison côte à côte.
3. **Guide la commande sur-mesure** via un configurateur en 11 étapes qui génère un **bon de commande PDF standardisé** pour le shaper.
4. **Donne au shaper un back-office** pour saisir ses modèles sans toucher au code, avec des règles de validation qui garantissent la cohérence des données.

---

## 2. Le « Comment » — architecture

### Vue d'ensemble

Application **découplée** : un front SPA et une API REST, déployés séparément.

```mermaid
flowchart LR
    subgraph Client["🌐 Navigateur"]
        SPA["SPA React + TypeScript<br/>Redux Toolkit · i18next<br/>Chart.js · SVG · react-pdf"]
    end

    subgraph Edge["Cloudflare Workers"]
        Static["Assets statiques<br/>(build Vite)"]
    end

    subgraph Railway["Railway (Docker)"]
        API["API Symfony 6<br/>+ API Platform 3"]
        DB[("MySQL")]
        Files["Stockage fichiers<br/>(images, PDF custom)"]
    end

    Mail["📧 Service mail<br/>(confirmations, notifications)"]
    Captcha["Cloudflare Turnstile<br/>(anti-bot)"]

    SPA -- "charge" --> Static
    SPA -- "REST JSON / JSON-LD<br/>cookie JWT HttpOnly" --> API
    API --> DB
    API --> Files
    API --> Mail
    API -- "vérifie le token" --> Captcha
```

### Découpage en couches

```mermaid
flowchart TB
    subgraph Front["Front — React"]
        direction TB
        C["Components<br/>(UI par domaine : Surfboard, Cart, Order…)"]
        H["Hooks métier<br/>(useBoardFilters, useSelectedDimension…)"]
        S["Redux slices<br/>(surfboard, cart, account, theme…)"]
        AX["Client API (axios)"]
        C --> H --> S --> AX
    end

    subgraph Back["Back — Symfony / API Platform"]
        direction TB
        R["Ressources API<br/>(entités exposées + filtres)"]
        ST["State Providers / Processors<br/>(logique avant/après persistance)"]
        V["Validators<br/>(règles métier)"]
        SV["Services<br/>(mail, PDF, upload, slug)"]
        E["Entités Doctrine"]
        R --> ST --> V --> E
        ST --> SV
    end

    AX -- HTTP --> R
```

### Modèle de données (simplifié)

```mermaid
erDiagram
    CATEGORIE ||--o{ BOARD : contient
    BOARD ||--o{ BOARD_DIMENSION : "se décline en"
    BOARD ||--o{ BOTTOM_SEGMENT : "bottom composé de"
    BOTTOM_SEGMENT }o--|| BOTTOM_TYPE : "est de type"
    BOARD }o--o{ SKILL_LEVEL : "adaptée à"
    BOARD }o--o{ FINS_SETTING : propose
    BOARD }o--|| FINS_SYSTEM : utilise
    USER ||--o{ ORDER : passe
    ORDER ||--o{ ORDER_ITEM : contient
    ORDER_ITEM }o--|| BOARD : "réfère"
    ORDER_ITEM }o--|| BOARD_DIMENSION : "dans la taille"
    USER ||--o{ MEDIA_OBJECT : "PDF custom"

    BOTTOM_SEGMENT {
        float start "0 → 1"
        float end "0 → 1"
        float intensity
        int orderIndex
    }
    BOARD_DIMENSION {
        string length
        string width
        string thickness
        float volume
        bool isStandard
        bool inStock
    }
```

### Choix d'architecture notables

| Choix | Pourquoi |
|---|---|
| **API Platform** plutôt que des contrôleurs à la main | CRUD, pagination, filtres et documentation OpenAPI générés ; la logique spécifique est isolée dans des *State Processors/Providers*. |
| **Champs bilingues « jumeaux »** (`description` / `descriptionPt`) | Simple à saisir pour le shaper, aucune jointure côté lecture ; le front choisit la colonne selon la langue active. |
| **JWT dans un cookie HttpOnly** | Le token n'est jamais accessible au JavaScript (protection XSS), avec une configuration CORS/cookies cross-site maîtrisée. |
| **Génération du PDF côté client** (`@react-pdf/renderer`) | Le client voit exactement ce qui sera envoyé ; le serveur ne fait que stocker le fichier. |
| **SVG paramétriques** plutôt qu'images statiques | Un seul composant dessine le bottom de *n'importe quelle* planche à partir de ses données. |

---

## 3. La logique métier en détail

### 3.1 Le schéma du bottom : un dessin piloté par des pourcentages

C'est la pièce la plus technique du projet. Le dessous d'une planche est une **suite de zones** (concaves) qui se succèdent du tail vers le nose. Plutôt que de stocker une image par modèle, chaque zone est stockée comme un **segment exprimé en fraction de la longueur de la planche** :

```
 TAIL                                                          NOSE
  0 %         35 %                    75 %                    100 %
  ├────────────┼───────────────────────┼────────────────────────┤
  │  VEE       │   DOUBLE CONCAVE      │    SINGLE CONCAVE      │
  │ start=0.00 │ start=0.35            │ start=0.75             │
  │ end=0.35   │ end=0.75              │ end=1.00               │
```

**Pourquoi des pourcentages ?** Une même description (« vee sur le premier tiers ») reste vraie quelle que soit la taille de la planche (5'8" ou 9'2"). La donnée est indépendante de l'échelle ; c'est le rendu qui convertit.

#### Règles de validation (back-end)

Le shaper saisit les segments dans le back-office ; l'API refuse toute donnée incohérente :

```mermaid
flowchart TD
    A["Segment soumis<br/>(start, end, type)"] --> B{"0 ≤ start ≤ 1<br/>0 ≤ end ≤ 1 ?"}
    B -- non --> X["❌ 422 : hors plage"]
    B -- oui --> C{"Chevauche un autre<br/>segment de la planche ?<br/><code>start < autre.end<br/>ET end > autre.start</code>"}
    C -- oui --> Y["❌ 422 : chevauchement"]
    C -- non --> D{"Type = spoon<br/>ET end < 100 % ?"}
    D -- oui --> Z["❌ 422 : le spoon doit<br/>finir au nose (end = 1)"]
    D -- non --> OK["✅ Persisté"]
```

#### Calcul du rendu (front-end)

Le dessin est un SVG de **680 × 340 unités**. La silhouette réelle de la planche (shortboard ou longboard) a été **vectorisée depuis les visuels du shaper** (détection du contour, lissage, courbes de Bézier) et sert de *masque* : rien ne déborde du contour.

Pour chaque segment :

```
position_x_fin   = end × 680                     // ex : 0.75 × 680 = 510 unités
remplissage      = silhouette réelle de la planche
                   mise à l'échelle :  scaleX = end,  scaleY = intensité du type
dégradé          = opaque côté tail → 70 % d'opacité en fin de segment
```

```mermaid
flowchart LR
    D["Segments API<br/>[{type, start, end}]"] --> S["Tri : end décroissant<br/>(spoon toujours au-dessus)"]
    S --> M["Pour chaque segment :<br/>x = end × 680"]
    M --> F["Forme du type<br/>(concave, vee, channel…)<br/>mise à l'échelle"]
    F --> CL["Découpe par la silhouette<br/>réelle (clipPath)"]
    CL --> L["Légende positionnée<br/>en absolu à start/end %"]
```

- **Ordre de superposition** : les segments sont dessinés du plus long au plus court, pour que les zones proches du tail restent visibles par-dessus ; le *spoon* est toujours dessiné en dernier.
- **Chaque type a sa géométrie** : bandes symétriques pour un *double channel*, forme épousant la silhouette pour un *single concave*, etc.
- **Plusieurs schémas sur la même page** (modale de comparaison) : chaque instance génère des identifiants SVG uniques pour éviter que le masque d'une planche « fuie » sur l'autre.

> 📸 **[IMAGE À AJOUTER]** — `docs/images/bottom-schema.png` : le schéma du bottom d'une planche avec plusieurs segments et leurs légendes.

### 3.2 Les jauges de forme : une échelle à 3 niveaux

Les caractéristiques de forme (rails, nose, tail, rocker d'entrée/sortie) sont stockées sur une **échelle 4 / 8 / 12**, et chaque valeur active une zone d'une barre à trois segments :

| Valeur | Zone mise en évidence | Exemple (rails) |
|:---:|---|---|
| `4`  | ▮▯▯ — gauche (25 %) | Thin |
| `8`  | ▯▮▯ — centre (50 %) | Medium |
| `12` | ▯▯▮ — droite (25 %) | Full |

Le même composant générique sert pour toutes les caractéristiques : seuls le titre et les libellés changent.

Le **rocker** (courbure) est, lui, dessiné comme un profil : la valeur détermine la hauteur de relevé du nose/tail, et le style *staged* ajoute un plat central à la courbe.

### 3.3 Le radar de performances

Cinq notes sur 5 (maniabilité, contrôle, tolérance, accroche des rails, vitesse) alimentent un **radar Chart.js**, avec les étoiles affichées sous chaque axe pour une lecture immédiate.

### 3.4 Filtrage par profil de surfeur

```mermaid
flowchart LR
    U["Surfeur<br/>niveau · type de vague<br/>longueur · volume min/max<br/>taille de vague min/max"] --> F["Filtrage côté client"]
    F --> R["Planches compatibles"]
    F -. "mémorisé (localStorage)" .-> U
```

- Les longueurs sont stockées au format surfeur (`6'0"`, `5'10"`) : elles sont **converties en pouces** (`pieds × 12 + pouces`) pour pouvoir être triées et comparées.
- Une planche correspond si **au moins une de ses déclinaisons** de dimensions entre dans les critères.
- Les filtres ne s'appliquent qu'à la validation et sont **restaurés** quand l'utilisateur revient d'une fiche produit.

### 3.5 Dimensions, prix et stock

Chaque modèle se décline en plusieurs tailles (`BoardDimension`), dont une marquée **standard** — sélectionnée par défaut et servant de référence au prix affiché. Une infobulle explique à quelle taille correspond le prix et propose soit de choisir cette taille, soit de faire une demande d'information pour une autre.

### 3.6 Le configurateur sur-mesure (« Custom shape »)

```mermaid
flowchart LR
    S1["1. Coordonnées"] --> S2["2. Dimensions"]
    S2 --> S3["3. Nose"] --> S4["4. Tail"]
    S4 --> S5["5. Bottom nose"] --> S6["6. Bottom milieu"]
    S6 --> S7["7. Bottom avant ailerons"] --> S8["8. Bottom après ailerons"]
    S8 --> S9["9. Rails"] --> S10["10. Commentaires"]
    S10 --> S11["11. Validation"]
    S11 --> PDF["📄 PDF généré<br/>dans le navigateur"]
    PDF --> API["Upload API<br/>(lié au compte)"]
    API --> M["📧 Shaper notifié"]
    API --> H["Historique<br/>« Mes formulaires »"]
```

- Chaque étape propose des **choix illustrés** (pictogramme de chaque forme de nose, tail, bottom…), validés par `react-hook-form`.
- L'état complet est centralisé dans **Redux** : on peut revenir en arrière sans rien perdre.
- Le PDF final reprend toutes les réponses **avec les illustrations**, dans un format identique pour chaque commande : le shaper reçoit une fiche de production exploitable directement.
- Réservé aux utilisateurs connectés ; chaque client retrouve l'historique de ses demandes.

> 📸 **[GIF À AJOUTER]** — `docs/images/custom-form.gif` : parcours du configurateur, de l'étape 1 jusqu'au PDF généré.

### 3.7 Tunnel de commande

```mermaid
sequenceDiagram
    actor C as Client
    participant F as Front (React)
    participant A as API (Symfony)
    participant DB as MySQL
    participant M as Mail

    C->>F: Ajoute planche + taille au panier
    F->>F: Panier (Redux)
    C->>F: Valide (adresse + acceptation CGV)
    F->>A: POST /api/orders (cookie JWT)
    A->>A: OrderProcessor : rattache l'utilisateur connecté
    A->>DB: Persiste Order + OrderItems (prix unitaire figé)
    A->>M: Confirmation client + notification shaper
    A-->>F: 201 Created
    F-->>C: Confirmation de commande
```

Le **prix unitaire est figé** dans la ligne de commande au moment de l'achat : une modification ultérieure du catalogue ne change pas les commandes passées. La date d'acceptation des CGV est horodatée.

---

## 4. Le visuel — la fonctionnalité en action

> 📸 Toutes les images ci-dessous sont à placer dans `docs/images/`. Remplacer chaque bloc « À AJOUTER » par la balise image correspondante (ex. `![Fiche planche](docs/images/board-detail.png)`).

### Catalogue & filtres

> 📸 **[IMAGE À AJOUTER]** — `docs/images/catalogue-filters.png` : liste des planches d'une catégorie avec le panneau de filtres ouvert (niveau, vague, volume).

### Fiche planche

> 📸 **[IMAGE À AJOUTER]** — `docs/images/board-detail.png` : fiche complète — photos, tableau des dimensions, prix + infobulle, radar de performances.

> 📸 **[IMAGE À AJOUTER]** — `docs/images/board-graphs.png` : onglets des graphiques (jauges rails/nose/tail, profil de rocker, schéma du bottom).

### Comparaison de deux planches

> 📸 **[GIF À AJOUTER]** — `docs/images/compare.gif` : ouverture de la modale de comparaison et navigation côte à côte.

### Configurateur sur-mesure

> 📸 **[GIF À AJOUTER]** — `docs/images/custom-form.gif` : (voir §3.6).

> 📸 **[IMAGE À AJOUTER]** — `docs/images/custom-pdf.png` : aperçu du PDF généré.

### Bilingue, thème sombre & mobile

> 📸 **[IMAGE À AJOUTER]** — `docs/images/dark-mode.png` : la même page en thème clair / sombre côte à côte.

> 📸 **[IMAGE À AJOUTER]** — `docs/images/mobile.png` : 2 ou 3 captures mobiles (accueil, fiche planche, panier).

> 💡 Astuce GIF : [ScreenToGif](https://www.screentogif.com/) (Windows) — viser < 10 Mo et ~800 px de large pour un affichage fluide sur GitHub.

---

## 5. Qualité, sécurité & production

**Sécurité**
- Authentification **JWT en cookie HttpOnly**, CORS restreint au domaine du front.
- **Limitation des tentatives de connexion** (rate limiter) avec retour du nombre d'essais restants.
- **Vérification d'e-mail** à l'inscription, réinitialisation de mot de passe par e-mail.
- **Cloudflare Turnstile** sur les formulaires publics (anti-bot).
- Assainissement du HTML riche côté front (DOMPurify).
- Secrets de production hors du code, injectés par variables d'environnement.

**Expérience utilisateur**
- Interface **bilingue EN / PT** (react-i18next + contenus bilingues en base).
- **Thème clair / sombre**, responsive mobile → desktop.
- Contenu de la page d'accueil **éditable par le shaper** (sections configurables depuis le back-office).
- URLs lisibles (slugs générés automatiquement pour chaque planche).

**Production**
- Back-end **conteneurisé (Docker)** et déployé sur Railway avec MySQL managé.
- Front buildé avec **Vite** et servi en edge par **Cloudflare Workers**.
- Migrations Doctrine versionnées, commandes de maintenance (rétro-remplissage des slugs, migration des contenus bilingues).
- ~300 commits front et ~200 commits back, workflow par branches de fonctionnalité et pull requests.

---

## 6. Stack technique

| Côté | Technologies |
|---|---|
| **Front** | React 18, TypeScript, Vite, Redux Toolkit, React Router 6, react-hook-form, i18next, Chart.js, SVG, @react-pdf/renderer, Leaflet, Bootstrap + Tailwind + SCSS |
| **Back** | PHP 8.1, Symfony 6.2, API Platform 3, Doctrine ORM, LexikJWT, Symfony Mailer, Dompdf |
| **Données** | MySQL |
| **Infra** | Docker, Railway, Cloudflare Workers, Cloudflare Turnstile |

---

<div align="center">

**Démo** : _[lien à ajouter une fois le nom de domaine en place]_ · **Contact** : _[votre LinkedIn / e-mail]_

</div>
