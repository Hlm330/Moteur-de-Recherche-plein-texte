# DevIndex

> Explorez le code à la source.

DevIndex est un moteur de recherche plein texte spécialisé dans les documentations techniques des langages de programmation.

Développé en Go dans le cadre du Code Lab Ydays de Ynov Campus, ce projet vise à concevoir un moteur de recherche complet, depuis l'exploration des pages web jusqu'au classement des résultats selon leur pertinence.

## Objectifs

- Concevoir un crawler web concurrent et respectueux des sites explorés.
- Construire un index inversé sans moteur de recherche externe.
- Implémenter des algorithmes de classement par pertinence.
- Optimiser le stockage et la consultation des index.
- Proposer une interface de recherche moderne et accessible.
- Mesurer la pertinence et les performances du moteur.

## Périmètre de recherche

| Langage | Source documentaire ciblée |
|---------|-----------------------------|
| Go | https://go.dev/doc/ |
| Python | https://docs.python.org/ |
| JavaScript | https://developer.mozilla.org/ |

L'exploration de ces sources sera soumise à la vérification de leurs règles d'accès et de leurs restrictions.

## Fonctionnalités prévues

### Exploration web

- [ ] Crawler concurrent avec goroutines et channels.
- [ ] File d'attente des URL.
- [ ] Respect du fichier robots.txt.
- [ ] Limitation du débit par domaine.
- [ ] Normalisation et déduplication des URL.
- [ ] Gestion de la profondeur d'exploration.
- [ ] Extraction du texte et des liens.

### Traitement et indexation

- [ ] Tokenisation du texte.
- [ ] Normalisation de la casse et des accents.
- [ ] Suppression des mots vides.
- [ ] Réduction des mots à leur racine.
- [ ] Construction d'un index inversé positionnel.

### Recherche et classement

- [ ] Classement TF-IDF.
- [ ] Classement BM25.
- [ ] Recherche avec opérateurs AND et OR.
- [ ] Recherche d'expressions exactes.
- [ ] Calcul du PageRank.
- [ ] Combinaison des scores BM25 et PageRank.
- [ ] Génération d'extraits avec mise en évidence des termes.
- [ ] Filtrage par langage de programmation.

### Stockage

- [ ] Persistance de l'index au format binaire.
- [ ] Compression des listes de positions et identifiants par encodage différentiel.
- [ ] Consultation de l'index sans chargement intégral en mémoire.

### Interface et API

- [ ] API REST.
- [ ] Pagination des résultats.
- [ ] Interface responsive.
- [ ] Sélection d'un ou plusieurs langages.
- [ ] Thème sombre et thème clair.
- [ ] Gestion des erreurs.

### Qualité et performances

- [ ] Tests unitaires.
- [ ] Tests d'intégration.
- [ ] Détection des accès concurrents non sécurisés.
- [ ] Benchmarks.
- [ ] Évaluation de la pertinence des résultats.
- [ ] Mesure des temps de réponse.

## Technologies

| Technologie | Utilisation |
|-------------|-------------|
| Go | Développement du moteur et du serveur |
| net/http | Communications HTTP et API REST |
| golang.org/x/net/html | Analyse des documents HTML |
| Goroutines et channels | Traitements concurrents |
| HTML5 | Structure de l'interface |
| CSS3 | Identité visuelle et responsive design |
| JavaScript | Interactions de l'interface |
| Git et GitHub | Gestion des versions |

Les mécanismes d'indexation, de recherche et de classement seront développés spécifiquement pour DevIndex, sans utiliser Elasticsearch, Meilisearch ou Lucene.

## Architecture

Le projet repose sur une architecture monolithique modulaire, organisée autour de deux points d'entrée : une commande d'indexation et un serveur de recherche.

```text
DevIndex/
├── cmd/
│   ├── indexation/
│   └── serveur/
├── internal/
│   ├── configuration/
│   ├── modeles/
│   ├── crawler/
│   ├── traitement/
│   ├── indexation/
│   ├── stockage/
│   ├── classement/
│   ├── recherche/
│   ├── controleurs/
│   ├── securite/
│   └── evaluation/
├── web/
│   ├── pages/
│   ├── css/
│   ├── js/
│   └── ressources/
├── donnees/
│   ├── documents/
│   ├── index/
│   └── journaux/
├── tests/
│   ├── integration/
│   └── references/
├── documentation/
├── .env.example
├── .gitignore
├── go.mod
└── README.md
```

Les dossiers de données sont destinés à être créés localement et ne sont pas suivis par Git.

## Installation

### Prérequis

- Go 1.27.1 ou version compatible supérieure.
- Git.
- Un navigateur web moderne.

### Récupération du projet

```bash
git clone https://github.com/Hlm330/Moteur-de-Recherche-plein-texte.git DevIndex
cd DevIndex
```

### Configuration

```bash
cp .env.example .env
```

Les paramètres locaux peuvent être modifiés dans le fichier `.env`.

## Utilisation

Les commandes suivantes correspondent au fonctionnement prévu de l'application. Elles seront disponibles après le développement des composants concernés.

### Indexation des documentations

```bash
go run ./cmd/indexation
```

### Démarrage du serveur

```bash
go run ./cmd/serveur
```

Adresse locale prévue :

http://localhost:8080

## Tests et qualité du code

Les commandes suivantes seront utilisées dès l'implémentation des premiers packages Go.

```bash
go test ./...
go test -race ./...
go vet ./...
go test -cover ./...
go test -bench=. ./...
```

## Sécurité et responsabilité

DevIndex est conçu pour respecter les ressources des sites explorés et limiter les risques liés au traitement de contenus externes.

Les mesures prévues comprennent :

- Le respect des restrictions d'exploration.
- La limitation du nombre et de la fréquence des requêtes.
- La validation des URL et des entrées utilisateur.
- La limitation de la taille des réponses HTTP.
- La protection contre les accès aux ressources internes non autorisées.
- La sécurisation des réponses du serveur HTTP.
- L'exclusion des secrets et des données générées du dépôt Git.

## Documentation

- [Cahier des charges](documentation/CAHIER_DES_CHARGES.pdf)
- [Charte graphique](documentation/CHARTE_GRAPHIQUE.pdf)

## Conventions de développement

- Organisation du code par responsabilité.
- Nommage explicite en français lorsque cela est pertinent.
- Commentaires concis en français.
- Commits réguliers suivant la convention Conventional Commits.
- Vérification du code avant chaque publication.
- Développement sur la branche principale.

## État du projet

Projet en cours de développement.

## Auteur

**Quentin Helm**

Étudiant en développement informatique à Ynov Campus.

Projet Code Lab Ydays 2026-2027.