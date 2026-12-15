# Vision Produit : Blog des Lauréats

## 1. Énoncé Point of View (POV)
- **Pour qui :** les visiteurs qui lisent les articles, les lauréats qui publient et les administrateurs qui modèrent, à Solicode Tanger.
- **Besoin :** un blog simple et minimaliste pour trouver vite des articles courts, avec images, organisés par catégories et par niveaux, dans une langue simple pour débutants.
- **Insight terrain :** d'après les interviews du 13/11/2026, les utilisateurs ont du mal à trouver rapidement les articles et à retrouver les anciennes publications, parce que le contenu est mal organisé et les descriptions trop longues.

```mermaid
flowchart LR
    V[Visiteurs] --> B[Besoin : lire rapidement]
    L[Lauréats] --> P[Besoin : publier leurs articles]
    A[Administrateurs] --> M[Besoin : modérer le contenu]

    B --> I[Problème identifié]
    P --> I
    M --> I

    I --> R[Contenu mal organisé]
    I --> D[Descriptions trop longues]
    I --> H[Anciennes publications difficiles à retrouver]
```

## 2. Énoncé de la Vision Produit (Product Goal)
- **Pour :** les visiteurs, les lauréats et les administrateurs de la communauté Solicode Tanger.
- **Qui :** veulent consulter, publier et modérer des articles d'expérience, sans se perdre dans une navigation compliquée.
- **Le produit :** le **Blog des Lauréats**.
- **Est une :** plateforme web de publication et de consultation d'articles, avec une application mobile de lecture.
- **Qui apporte :** un espace centralisé et modéré où les articles sont classés par catégories et par niveaux, avec une description courte et une image pour chacun.
- **Contrairement aux :** contenus dispersés et difficiles à retrouver, sans organisation ni historique.
- **Notre produit :** offre une lecture simple en langue accessible, des filtres par catégorie, niveau et vues, un historique et des profils de lauréats.

```mermaid
flowchart TD
    U[Utilisateurs du Blog des Lauréats] --> P[Blog des Lauréats]

    P --> Q[Lire des articles simplement]
    P --> PUB[Publier des articles]
    P --> MOD[Modérer les publications]

    P --> F[Filtres par catégorie et niveau]
    P --> H[Historique des articles]
    P --> PROF[Profils des lauréats]

    Q --> V[Un espace centralisé]
    PUB --> V
    MOD --> V
    F --> V
    H --> V
    PROF --> V
```

## 3. Piliers Stratégiques
- **Simplicité :** interface minimaliste, navigation bien organisée, descriptions courtes.
- **Découverte :** filtres par catégorie, niveau et vues, recherche par titre ou mot-clé, recommandations et historique.
- **Qualité éditoriale :** articles modérés avant publication, langue simple, articles avec images.
- **Valorisation des auteurs :** profil de lauréat et profil personnel, avec la liste de ses articles publiés.

```mermaid
mindmap
  root((Piliers stratégiques))
    Simplicité
      Interface minimaliste
      Navigation organisée
      Descriptions courtes
    Découverte
      Filtres par catégorie
      Filtres par niveau
      Recherche
      Historique
      Recommandations
    Qualité éditoriale
      Modération
      Langue simple
      Articles avec images
    Valorisation des auteurs
      Profil de lauréat
      Profil personnel
      Liste des articles
```

## 4. Indicateurs de Succès (objectifs, pas des résultats)
- Les indicateurs ci-dessous sont des objectifs fixés dans la note de cadrage : ils ne sont pas atteints à ce jour.
- Au moins 50 articles hébergés au premier trimestre.
- Temps de chargement d'un article inférieur à 300 ms.
- Interface 100 % responsive.
- Aucun de ces trois objectifs n'est mesuré ni validé en Sprint 0 : ils seront vérifiés lors des sprints suivants.

```mermaid
flowchart TD
    O[Objectifs du produit] --> A[Au moins 50 articles]
    O --> C[Chargement inférieur à 300 ms]
    O --> R[Interface 100 % responsive]

    A --> M[Mesure prévue lors des prochains sprints]
    C --> M
    R --> M

    M --> S[Objectifs à vérifier]
    S -->|Non atteint| A1[Améliorer le produit]
```

## Documents associés
- [Note de cadrage](../cadrage/note-cadrage.md)
- [Stack technique](../cadrage/stack-technique.md)
- [Carte d'Empathie](../analyse/empathie.md)
- [Fiches Personas](../analyse/personas.md)
- [Product Backlog](../../scrum/product-backlog.md)