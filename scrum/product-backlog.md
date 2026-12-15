# Product Backlog initial : Blog des Lauréats

## 1. Règles du Backlog

Le backlog regroupe les besoins du Blog des Lauréats, classés par priorité. Il est construit à partir de la Vision Produit et des Personas et pourra évoluer avec les retours du Product Owner.

- **Format :** « En tant que [utilisateur], je veux [action] afin de [bénéfice]. »
- **INVEST :** Indépendante, Négociable, apporte de la Valeur, Estimable, Petite et Testable.
- **Story Points :** estimation de l'effort avec Fibonacci : **1, 2, 3, 5, 8**.
- **MoSCoW :** **Must Have** (indispensable), **Should Have** (important), **Could Have** (facultatif), **Won't Have** (non prévu actuellement).

Les estimations et les priorités sont des propositions à confirmer avec le Product Owner. Chaque User Story devra être vérifiée à partir de critères d'acceptation lors de sa préparation.

```mermaid
flowchart TD
    V[Vision Produit] --> B[Product Backlog]
    P[Personas] --> B
    PO[Product Owner] -->|Valide les besoins et les priorités| B

    B --> F[User Story]
    F --> F1[En tant que utilisateur]
    F --> F2[Je veux réaliser une action]
    F --> F3[Afin d'obtenir un bénéfice]

    F1 --> I[La méthode INVEST vérifie la qualité]
    F2 --> I
    F3 --> I

    I --> IND[I - Indépendante]
    IND --> IND1[Peut être développée seule]
    IND --> IND2[Limite les dépendances avec les autres User Stories]

    I --> NEG[N - Négociable]
    NEG --> NEG1[La solution peut être discutée]
    NEG --> NEG2[Le besoin reste plus important que les détails]

    I --> VAL[V - Valuable ou Valeur]
    VAL --> VAL1[Apporte un avantage à l'utilisateur]
    VAL --> VAL2[Exemple : lire un article publié]

    I --> EST[E - Estimable]
    EST --> EST1[L'équipe peut prévoir l'effort]
    EST --> EST2[Story Points : 1, 2, 3, 5, 8]

    I --> PET[S - Petite]
    PET --> PET1[Assez petite pour un Sprint]
    PET --> PET2[Peut être découpée si elle est trop grande]

    I --> TEST[T - Testable]
    TEST --> TEST1[Possède des critères d'acceptation]
    TEST --> TEST2[On peut vérifier si elle est terminée]

    IND2 --> OK[Une User Story de qualité]
    NEG2 --> OK
    VAL2 --> OK
    EST2 --> OK
    PET2 --> OK
    TEST2 --> OK

    OK --> SP[Prioriser avec MoSCoW]
    SP --> M1[Must Have : indispensable]
    SP --> M2[Should Have : important]
    SP --> M3[Could Have : facultatif]
    SP --> M4[Won't Have : non prévu]
    M1 --> AC[Préparer les critères d'acceptation]
    M2 --> AC
    M3 --> AC
    M4 --> AC
    AC --> SPRINT[Prête pour le Sprint Planning]
```

## 2. Epics

1. **Lecture & Recherche :** accueil, consultation des articles, catégories, tags et recherche.
2. **Auteurs & Profils :** connexion, profils et annuaire des lauréats.
3. **Rédaction & Modération :** rédaction, modification et validation des articles.
4. **Administration & API :** gestion des catégories, des rôles, des permissions et API JSON.

```mermaid
mindmap
  root((Blog des Lauréats))
    Lecture & Recherche
      Accueil
      Consultation des articles
      Catégories
      Tags
      Recherche
    Auteurs & Profils
      Connexion
      Profils
      Annuaire des lauréats
    Rédaction & Modération
      Rédaction
      Modification
      Validation
    Administration & API
      Catégories
      Rôles
      Permissions
      API JSON
```

## 3. Product Backlog ordonné selon MoSCoW

```mermaid
flowchart TD
    B[Product Backlog ordonné] --> M[Must Have]
    B --> S[Should Have]
    B --> C[Could Have]
    B --> W[Won't Have]

    M --> M1[Le produit ne fonctionne pas sans elle]
    M --> M2[Exemple : lire un article publié]
    M --> M3[Le risque est élevé si elle est absente]
    M --> MM[À réaliser en premier]

    S --> S1[Apporte une valeur importante]
    S --> S2[Peut attendre quelques sprints]
    S --> S3[Exemple : consulter l'annuaire des lauréats]
    S --> SS[À réaliser après les Must Have]

    C --> C1[Améliore l'expérience utilisateur]
    C --> C2[Réalisable si le temps reste disponible]
    C --> C3[Exemple : partager un article]
    C --> CC[À réaliser en dernier]

    W --> W1[Pas prévu dans cette version]
    W --> W2[Peut être discuté plus tard]
    W --> W3[Une nouvelle idée doit être validée]
    W --> WW[Ne bloque pas le MVP actuel]
```

### Must Have — Indispensable

| ID | User Story | Epic | SP |
|---|---|---|---:|
| US-01 | En tant que lecteur, je veux lire un article publié afin de découvrir l'expérience d'un lauréat. | Lecture & Recherche | 2 |
| US-02 | En tant que lecteur, je veux voir les derniers articles sur l'accueil afin de découvrir les nouveautés. | Lecture & Recherche | 3 |
| US-03a | En tant que lecteur, je veux filtrer les articles par catégorie afin de trouver les sujets qui m'intéressent. | Lecture & Recherche | 2 |
| US-03b | En tant qu'administrateur, je veux gérer les catégories afin d'organiser les articles. | Administration & API | 3 |
| US-04 | En tant que lauréat, je veux me connecter et modifier mon profil afin de présenter mon parcours. | Auteurs & Profils | 3 |
| US-05 | En tant que lauréat connecté, je veux rédiger et modifier mes articles avec des tags afin de partager mon expérience. | Rédaction & Modération | 5 |
| US-06 | En tant que lauréat, je veux enregistrer un brouillon et le soumettre à validation afin de faire vérifier mon article avant publication. | Rédaction & Modération | 5 |
| US-07 | En tant que lecteur, je veux rechercher et filtrer les articles sans recharger la page afin de trouver rapidement un contenu. | Lecture & Recherche | 5 |
| US-08a | En tant que modérateur, je veux accepter ou refuser les articles soumis afin de garantir la qualité des publications. | Rédaction & Modération | 5 |
| US-08b | En tant qu'administrateur, je veux gérer les rôles et permissions afin de sécuriser les accès au site. | Administration & API | 3 |

```mermaid
flowchart LR
    US1[Lire les articles] --> VA[Valeur pour le lecteur]
    US2[Voir les nouveautés] --> VA
    US3[Filtrer les contenus] --> VA
    US4[Modifier le profil] --> AUT[Auteurs valorisés]
    US5[Rédiger les articles] --> AUT
    US6[Soumettre à validation] --> QUAL[Qualité garantie]
    US7[Rechercher rapidement] --> VA
    US8[Accepter ou refuser] --> QUAL
    US9[Gérer les permissions] --> SEC[Accès sécurisé]
```

### Should Have — Important

| ID | User Story | Epic | SP |
|---|---|---|---:|
| US-09 | En tant que visiteur, je veux consulter l'annuaire des lauréats afin de découvrir leurs parcours. | Auteurs & Profils | 3 |
| US-10 | En tant que lecteur, je veux voir le temps de lecture estimé afin de savoir combien de temps prévoir. | Lecture & Recherche | 1 |
| US-11 | En tant qu'application cliente autorisée, je veux accéder aux données via une API JSON sécurisée afin de réutiliser les contenus. | Administration & API | 3 |

```mermaid
flowchart TD
    S[Should Have] --> A[Annuaire des lauréats]
    S --> T[Temps de lecture]
    S --> API[API JSON sécurisée]

    A --> D[Découverte des parcours]
    T --> C[Meilleure planification de la lecture]
    API --> R[Réutilisation des contenus]
```

### Could Have — Facultatif

| ID | User Story | Epic | SP |
|---|---|---|---:|
| US-12 | En tant que lecteur, je veux partager un article afin de le faire découvrir à d'autres personnes. | Lecture & Recherche | 2 |

```mermaid
flowchart LR
    U[Utilisateur lit un article] --> SH[Partage l'article]
    SH --> D[Découverte par d'autres personnes]
    D --> P[Plus de lecteurs et plus de visibilité]
```

### Won't Have — Non prévu actuellement

Aucune des fonctionnalités demandées n'est placée dans cette catégorie pour le moment. Les nouvelles idées seront discutées avec le Product Owner avant d'être ajoutées au backlog.

```mermaid
flowchart TD
    I[Nouvelle idée] --> D[Discussion avec le Product Owner]
    D -->|Prioritaire| B[Ajout au Product Backlog]
    D -->|Reportée| W[Won't Have pour cette version]
    W -->|Retour futur| D
```

## 4. Règles métier à retenir

- Le cycle d'un article comprend les statuts : `brouillon`, `en attente`, `publié` et `archivé`.
- Seuls les articles publiés sont visibles par les visiteurs.
- L'API prévue utilise le préfixe `/api/v1/` et Laravel Sanctum pour protéger les routes concernées.

```mermaid
stateDiagram-v2
    [*] --> Brouillon
    Brouillon --> EnAttente: Soumettre à validation
    EnAttente --> Publié: Accepter l'article
    EnAttente --> Brouillon: Refuser ou demander une modification
    Publié --> Archivé: Archiver l'article
    Archivé --> [*]

    state "Brouillon" as Brouillon
    state "En attente" as EnAttente
    state "Publié" as Publié
    state "Archivé" as Archivé
```

```mermaid
flowchart TD
    A[Article soumis] --> B{Article accepté ?}
    B -->|Oui| C[Statut : publié]
    C --> D[Visible par les visiteurs]
    B -->|Non| E[Statut : brouillon]
    E --> F[Modification possible]

    G[Route API] --> H[Préfixe /api/v1/]
    H --> I[Authentification Laravel Sanctum]
    I --> J[Accès autorisé]
```

## 5. Validation

Ce Product Backlog initial sera relu et validé avec le Product Owner. Les User Stories, leurs estimations et leurs priorités pourront être ajustées avant les prochains Sprints.

```mermaid
flowchart TD
    B[Product Backlog initial] --> R[Relecture]
    R --> PO[Validation avec le Product Owner]
    PO --> D[Décision]
    D -->|Accepté| S[Préparation des prochains Sprints]
    D -->|À ajuster| M[Modifier les User Stories]
    M --> E[Réévaluer les Story Points]
    E --> P[Réviser les priorités]
    P --> PO
```

> **Remarque :** US-03 et US-08 ont été séparées en deux User Stories chacune, car elles concernent des utilisateurs et des responsabilités différents. Ce découpage facilite leur estimation et leur réalisation selon INVEST.
