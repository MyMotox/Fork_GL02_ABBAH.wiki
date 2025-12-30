# 📚 DEVELOPER_GUIDE — GIFT Exam Manager CLI

> Guide de maintenance et d'architecture pour les développeurs

---

## 📋 Table des matières

1. [Introduction & Vision](#-introduction--vision)
2. [Stack Technique](#-stack-technique)
3. [Organisation du Code](#-organisation-du-code)
4. [Flux de Données](#-flux-de-données)
5. [Guide de Maintenance](#-guide-de-maintenance)
6. [Pistes d'Évolution & Dette Technique](#-pistes-dévolution--dette-technique)

---

## 🎯 Introduction & Vision

### Objectif du projet

**GIFT Exam Manager** est une application CLI Node.js conçue pour gérer et générer des examens au format GIFT (General Import Format Template), un standard utilisé par Moodle.

### Philosophie technique

| Principe | Description |
|----------|-------------|
| **Modularité** | Séparation claire entre parsing, modèles, utilitaires et CLI |
| **Extensibilité** | Architecture permettant d'ajouter de nouveaux types de questions |
| **Robustesse** | Validation des données et gestion des erreurs à chaque couche |
| **Traçabilité** | Système de logging intégré pour le débogage |

### Fonctionnalités principales

- 🔍 Recherche et visualisation de questions dans une banque GIFT
- 📝 Sélection interactive et export d'examens
- 🎮 Simulation d'examen en mode interactif
- 👤 Génération de fiches vCard enseignant
- 📊 Analyse statistique et comparaison de profils d'examen (graphiques Vega-Lite)
- ✅ Validation de conformité des formats GIFT et vCard

---

## 🛠 Stack Technique

| Technologie | Version | Utilité |
|-------------|---------|---------|
| **Node.js** | 18+ | Runtime JavaScript |
| **@caporal/core** | ^3.1.5 | Framework CLI (parsing arguments, commandes, aide) |
| **Jasmine** | ^5.13.0 | Tests unitaires |
| **Vega** | ^5.17.0 | Génération de visualisations |
| **Vega-Lite** | ^4.17.0 | Spécification déclarative de graphiques |
| **canvas** | ^3.2.0 | Rendu des graphiques (optionnel) |
| **colors** | ^1.4.0 | Coloration de la sortie console |

### Fichiers de configuration

```
package.json          # Dépendances et scripts npm
.gitignore            # Fichiers ignorés par Git
```

---

## 📁 Organisation du Code

```
Fork_GL02_ABBAH/
├── src/                          # Code source principal
│   ├── cli/                      # 🖥️ Interface ligne de commande
│   │   ├── questionCli.js        # Point d'entrée principal (commandes CLI)
│   │   ├── caporalCli.js         # [Legacy] Exemple pédagogique TD
│   │   └── data/                 # Fichiers GIFT de test (banque locale)
│   │
│   ├── classes/                  # 📦 Modèles de données
│   │   ├── Question.js           # Modèle Question (id, text, type, responses)
│   │   ├── Reponse.js            # Modèle Réponse (text, correct, feedback)
│   │   ├── ExamSelection.js      # Singleton de sélection (persistance JSON)
│   │   ├── Teacher.js            # Modèle Enseignant + validation vCard
│   │   ├── VerificationExam.js   # Validation d'examen (doublons, limites)
│   │   └── POI.js                # [Legacy] Point of Interest (TD)
│   │
│   ├── parsers/                  # 🔄 Parsing de fichiers
│   │   ├── QuestionParser.js     # Parser GIFT principal (utilisé)
│   │   ├── GiftParser.js         # Parser GIFT alternatif (simplifié)
│   │   └── VpfParser.js          # [Legacy] Parser VPF (TD)
│   │
│   ├── utils/                    # 🔧 Utilitaires
│   │   ├── loadBank.js           # Chargement récursif d'une banque GIFT
│   │   ├── GiftExporter.js       # Export de questions en format GIFT
│   │   ├── VCard.js              # Génération de fichiers vCard
│   │   ├── ConformiteFormats.js  # Validation GIFT et vCard
│   │   ├── SecureData.js         # Vérification sécurité des données
│   │   ├── simulateExam.js       # Mode simulation interactif
│   │   └── selection.json        # Persistance de la sélection active
│   │
│   ├── profiling/                # 📊 Analyse statistique
│   │   ├── index.js              # Point d'entrée du module
│   │   ├── profileGenerator.js   # Génération de profils d'examen
│   │   ├── profileComparator.js  # Comparaison de deux profils
│   │   └── vegaCharts.js         # Génération des specs Vega-Lite
│   │
│   ├── logging/                  # 📝 Journalisation
│   │   └── logger.js             # Logger centralisé (fichier + console)
│   │
│   └── exports/                  # 📤 Fichiers générés
│       └── *.gift, *.vcf         # Examens et vCards exportés
│
├── spec/                         # 🧪 Tests unitaires Jasmine
│   ├── classes/                  # Tests des modèles
│   │   ├── question.spec.js
│   │   ├── examSelection.spec.js
│   │   └── teacher.spec.js
│   └── parsers/                  # Tests des parsers
│       └── giftParser.spec.js
│
├── outputs/                      # 📈 Sorties Vega-Lite (JSON)
├── documents/                    # 📄 Documentation projet
└── logs/                         # 📋 Fichiers de log (auto-généré)
```

### Détail des responsabilités

#### `src/cli/questionCli.js` — Point d'entrée

Fichier principal définissant toutes les commandes CLI via Caporal :

```javascript
// Commandes disponibles
cli.command("menu", ...)      // Affiche l'aide
cli.command("view", ...)      // Visualise une question
cli.command("search", ...)    // Recherche textuelle
cli.command("select", ...)    // Ajoute à la sélection
cli.command("list", ...)      // Liste la sélection
cli.command("clear", ...)     // Vide la sélection
cli.command("export", ...)    // Exporte en GIFT
cli.command("vcard", ...)     // Génère une vCard
cli.command("simulate", ...)  // Simulation d'examen
cli.command("validate", ...)  // Validation format
cli.command("generate-profile", ...)   // Profil statistique
cli.command("compare-profiles", ...)   // Comparaison
```

#### `src/classes/` — Modèles métier

| Fichier | Responsabilité |
|---------|----------------|
| `Question.js` | Représente une question GIFT avec getters et méthode `equal()` |
| `Reponse.js` | Modèle simple (text, correct, feedback) |
| `ExamSelection.js` | **Singleton** gérant la sélection persistée dans `selection.json` |
| `Teacher.js` | Modèle Enseignant avec validation ABNF des champs |
| `VerificationExam.js` | Validation métier (15-20 questions, pas de doublons) |

#### `src/parsers/` — Parsing GIFT

| Fichier | Description |
|---------|-------------|
| `QuestionParser.js` | Parser principal, supporte multichoice, truefalse, shortanswer |
| `GiftParser.js` | Version simplifiée, multichoice uniquement |

> **Note** : `QuestionParser.js` est le parser utilisé par `loadBank.js`.

---

## 🔄 Flux de Données

### Architecture générale

```mermaid
flowchart TB
    subgraph CLI["🖥️ CLI (questionCli.js)"]
        CMD[Commande utilisateur]
    end

    subgraph Parsing["🔄 Parsing"]
        LP[loadBank.js]
        QP[QuestionParser.js]
    end

    subgraph Models["📦 Modèles"]
        Q[Question]
        R[Réponse]
        ES[ExamSelection]
    end

    subgraph Utils["🔧 Utilitaires"]
        GE[GiftExporter]
        VC[VCard]
        SIM[simulateExam]
    end

    subgraph Profiling["📊 Profiling"]
        PG[ProfileGenerator]
        VG[VegaCharts]
    end

    subgraph Storage["💾 Stockage"]
        GIFT[(Fichiers .gift)]
        JSON[(selection.json)]
        OUT[(outputs/)]
    end

    CMD --> LP
    LP --> QP
    QP --> Q
    Q --> R
    ES --> JSON

    CMD --> ES
    ES --> GE
    GE --> GIFT

    CMD --> SIM
    SIM --> Q

    CMD --> PG
    PG --> VG
    VG --> OUT
```

### Cycle de vie d'une commande `search`

```mermaid
sequenceDiagram
    participant User as 👤 Utilisateur
    participant CLI as questionCli.js
    participant LB as loadBank.js
    participant QP as QuestionParser.js
    participant Q as Question[]

    User->>CLI: gift search data "Ultimate"
    CLI->>LB: loadBank("data")
    LB->>QP: parseGift(contenu)
    QP->>Q: Création des objets Question
    Q-->>LB: [Question, Question, ...]
    LB-->>CLI: allQuestions[]
    CLI->>CLI: filter(q => q.text.includes("Ultimate"))
    CLI-->>User: Affiche les résultats
```

### Cycle de vie d'un export d'examen

```mermaid
sequenceDiagram
    participant User as 👤 Utilisateur
    participant CLI as questionCli.js
    participant ES as ExamSelection
    participant VE as VerificationExam
    participant GE as GiftExporter

    User->>CLI: gift export ./examen.gift
    CLI->>ES: list()
    ES-->>CLI: [Question, ...]
    CLI->>VE: checkQuestions(questions)
    VE-->>CLI: { valid: true/false }
    alt Validation OK
        CLI->>GE: saveToFile(questions, path)
        GE-->>User: Fichier créé ✅
    else Validation KO
        CLI-->>User: Erreur ❌
    end
```

---

## 🔧 Guide de Maintenance

### ⚙️ Installation de l'environnement

```bash
# 1. Cloner le dépôt
git clone <repo-url>
cd Fork_GL02_ABBAH

# 2. Installer les dépendances
npm install

# 3. (Optionnel) Installation globale
npm link
```

> **Prérequis** : Node.js 18+

### 🚀 Lancer l'application

```bash
# Méthode directe
cd src/cli
node questionCli.js <commande>

# Méthode globale (après npm link)
gift <commande>
```

### 🧪 Exécuter les tests

```bash
# Lancer tous les tests Jasmine
npm test

# Structure des tests
spec/
├── classes/
│   ├── question.spec.js
│   ├── examSelection.spec.js
│   └── teacher.spec.js
└── parsers/
    └── giftParser.spec.js
```

### 📏 Conventions de code

#### Nommage

| Type | Convention | Exemple |
|------|------------|---------|
| Fichiers | PascalCase pour classes, camelCase pour utils | `Question.js`, `loadBank.js` |
| Classes | PascalCase | `ExamSelection`, `GiftParser` |
| Fonctions | camelCase | `parseGift()`, `loadBank()` |
| Constantes | UPPER_SNAKE_CASE | `SAVE_FILE` |

#### Patterns utilisés

| Pattern | Utilisation | Fichier |
|---------|-------------|---------|
| **Singleton** | Sélection d'examen persistée | `ExamSelection.js` |
| **Prototype** | Modèles de données | `Question.js`, `Teacher.js` |
| **Factory** | Création d'objets Question/Réponse | `QuestionParser.js` |
| **Static Methods** | Utilitaires sans état | `VerificationExam.js`, `GiftExporter.js` |

#### Règles d'or

1. **Toujours logger** les opérations importantes via `Logger`
2. **Valider en entrée** avant tout traitement (utiliser `ConformiteFormats.js`)
3. **Ne jamais modifier** les fichiers dans `data/` — ce sont les sources de test
4. **Exporter proprement** via `module.exports` en fin de fichier
5. **Documenter** les paramètres avec JSDoc :

```javascript
/**
 * @param {string} id - Identifiant unique de la question
 * @param {string} text - Énoncé de la question
 * @param {string} type - Type: multichoice|truefalse|shortanswer
 * @param {Array<Reponse>} responses - Liste des réponses possibles
 */
```

### 📝 Ajouter une nouvelle commande CLI

```javascript
// Dans questionCli.js, ajouter :
cli
.command("ma-commande", "Description de la commande")
.argument("<arg>", "Description de l'argument")
.option("--option", "Description de l'option")
.action(({ args, options, logger }) => {
    Logger.startOperation('Ma commande');
    // ... logique
    Logger.endOperation('Ma commande');
});
```

### 📊 Visualiser les graphiques générés

Les fichiers JSON Vega-Lite sont sauvegardés dans `./outputs/`.

Pour les visualiser :
1. Ouvrir dans un navigateur

---

## 🚀 Pistes d'Évolution & Dette Technique

### 📈 Améliorations prioritaires (Roadmap)

| Priorité | Amélioration | Justification |
|----------|--------------|---------------|
| 🔴 **Haute** | Ajouter plus de types de questions | Seuls `multichoice`, `truefalse`, `shortanswer` sont supportés. GIFT supporte aussi `matching`, `numerical`, `essay`. |
| 🟠 **Moyenne** | Implémenter une API REST | Permettrait une intégration avec des outils tiers (Moodle, LMS). |
| 🟠 **Moyenne** | Interface Web | Remplacer la CLI par une UI web pour les utilisateurs non-techniques. |
| 🟢 **Basse** | Internationalisation (i18n) | Messages actuellement en français uniquement. |

### ⚠️ Dette technique identifiée

#### 1. Tests incomplets

Les tests couvrent uniquement les modèles et un parser. Manquent :
- Tests du CLI (commandes)
- Tests des utilitaires (`GiftExporter`, `simulateExam`)
- Tests du module profiling

### 📄 Format GIFT (.gift)

Le format GIFT est un fichier texte standard. Notre implémentation suit ces règles spécifiques :

#### En-tête de question
- Format : `::ID:: Texte de la question {`
- `ID` : Identifiant unique (ex: "Q1", "U5 p49 GR2.5")
- `Texte` : Énoncé de la question

#### Corps des réponses (entre `{` et `}`)

| Symbole | Signification | Exemple |
|---------|---------------|---------|
| `=` | Bonne réponse | `=Vrai` |
| `~` | Mauvaise réponse | `~Faux` |
| `#` | Feedback (optionnel) | `~Faux #C'est incorrect` |

#### Types supportés

1. **Vrai/Faux**
   ```gift
   ::Q1:: La Terre est plate {F}
   ```
   ou
   ```gift
   ::Q1:: La Terre est plate {FALSE}
   ```

2. **Choix Multiple (QCM)**
   Attention : doit contenir au moins une bonne réponse (`=`).
   ```gift
   ::Q2:: Quelle est la couleur du cheval blanc ? {
     ~Gris #Non
     =Blanc #Oui !
     ~Noir
   }
   ```

3. **Réponse Courte**
   Toutes les réponses prévues sont préfixées par `=` (toutes acceptées).
   ```gift
   ::Q3:: 2 + 2 = ? {
     =4
     =Quatre
   }
   ```

### 📇 Format vCard (.vcf)

Le générateur vCard produit des fichiers compatibles version 3.0 ou 4.0.

#### Champs obligatoires

| Champ | Description | Format attendu |
|-------|-------------|----------------|
| `BEGIN:VCARD` | Début fichier | Fixe |
| `VERSION` | Version | `3.0` ou `4.0` |
| `FN` | Nom complet | Texte libre (Prénom) |
| `BDAY` | Anniversaire | `JJ/MM/AAAA` |
| `EMAIL` | Adresse e-mail | `texte@domaine.com` |
| `TEL` | Téléphone | `0123456789` (10 chiffres) |
| `ORG` | Organisation | Texte libre |
| `END:VCARD` | Fin fichier | Fixe |

#### Exemple de fichier généré

```vcard
BEGIN:VCARD
VERSION:3.0
FN:Jean Dupont
BDAY:15/03/1985
EMAIL:jean.dupont@univ.fr
TEL:0612345678
ORG:Université de Technologie
END:VCARD
```

### 🎯 Prochaines étapes suggérées

1. **Corriger les bug**
2. **Augmenter la couverture de tests** à 80%+

---

## 📚 Ressources

- [Format GIFT (Moodle)](https://docs.moodle.org/en/GIFT_format)
- [Caporal.js Documentation](https://caporal.io/)
- [Jasmine Testing Framework](https://jasmine.github.io/)
- [Vega-Lite Specification](https://vega.github.io/vega-lite/)

---

Dernière mise à jour : 30/12/25