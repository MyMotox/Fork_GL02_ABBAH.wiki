# 👤 Guide utilisateur - Outil de gestion d'examens GIFT

**Projet GL02 - Groupe ABBAH - V1.1**  
Outil de gestion et de génération d'examens au format GIFT

---

## 📜 Introduction

Cet outil en ligne de commande permet aux enseignants de :
- Rechercher et visualiser des questions issues d'une base certifiée
- Créer des examens au format GIFT
- Générer des fiches vCard enseignant
- Simuler des passations d'examen
- Analyser et comparer des profils d'examens

---

## 🔧 1. Installation

### Prérequis
- **Node.js 18+** : [https://nodejs.org/](https://nodejs.org/)

### Installation des dépendances

Ouvrez un terminal à la racine du projet et exécutez :

```bash
npm install
```

### Deux options d'utilisation

**Option A — Utilisation directe via Node.js**
```bash
cd src/cli
node questionCli.js <commande>
```

**Option B — Installation globale (recommandée)**
```bash
npm install
npm i -g
npm link
gift <commande>
```

Après l'installation globale, vous pouvez utiliser `gift` depuis n'importe quel répertoire.

---

## 💻 2. Accès rapide - Menu d'aide

Pour afficher toutes les commandes disponibles :

```bash
node questionCli.js
# ou
node questionCli.js menu
# ou (si installation globale)
gift menu
```

---

## 🔑 3. Fonctionnalités principales

### 📋 3.1 Gestion des questions

#### Visualiser une question

Affiche le contenu complet d'une question (texte, réponses, format GIFT).

```bash
node questionCli.js view <répertoire> <id>
```

**Exemple :**
```bash
node questionCli.js view data "U5 p49 GR2.5"
```

#### Rechercher une question

Recherche des questions par mot-clé dans le texte.

```bash
node questionCli.js search <répertoire> <texte>
```

**Exemple :**
```bash
node questionCli.js search data "Ultimate"
```

---

### 📤 3.2 Création d'examens

#### Sélectionner une question

Ajoute une question à votre sélection temporaire pour créer un examen.

```bash
node questionCli.js select <répertoire> <id>
```

**Exemple :**
```bash
node questionCli.js select data "U5 p49 GR2.5"
```

#### Afficher la sélection actuelle

Visualise toutes les questions actuellement sélectionnées.

```bash
node questionCli.js list
```

#### Vider la sélection

Supprime toutes les questions de la sélection en cours.

```bash
node questionCli.js clear
```

#### Exporter un examen au format GIFT

Génère un fichier `.gift` conforme aux spécifications ABNF, prêt à être importé dans Moodle.

```bash
node questionCli.js export <fichier-sortie>
```

**Exemple :**
```bash
node questionCli.js export ./exports/examen.gift
```

**Note :** L'outil vérifie automatiquement que l'examen contient entre 15 et 20 questions.

---

### 📝 3.3 Simulation d'examen

Permet de passer un examen interactivement en ligne de commande.

```bash
node questionCli.js simulate <fichier-examen>
```

**Exemple :**
```bash
node questionCli.js simulate ./exports/examen.gift
```

**Fonctionnement :**
- Les questions sont posées une par une
- Entrez vos réponses
- Un bilan final affiche votre score et les corrections

---

### 🪪 3.4 Génération de vCard enseignant

Crée une fiche de contact au format vCard (`.vcf`) pour un enseignant.

```bash
node questionCli.js vcard <version> <prénom> <anniversaire> <email> <téléphone> <organisation> [--out <fichier-sortie>]
```

**Exemple :**
```bash
node questionCli.js vcard "3.0" "Jean" "15/03/1985" "jean.dupont@mail.fr" "0123456789" "UTC" --out ./exports/enseignant.vcf
```

**Paramètres :**
- `version` : Version vCard (ex: "3.0")
- `prénom` : Prénom de l'enseignant
- `anniversaire` : Date au format JJ/MM/AAAA
- `email` : Adresse email
- `téléphone` : Numéro de téléphone
- `organisation` : Établissement (ex: "UTC")
- `--out` : Fichier de sortie (optionnel)

---

### ✓ 3.5 Validation et sécurité

#### Valider un fichier

Vérifie la conformité d'un fichier GIFT ou vCard.

```bash
node questionCli.js validate <fichier>
```

**Exemple :**
```bash
node questionCli.js validate ./exports/examen.gift
```

**Vérifications effectuées :**
- Format conforme aux spécifications
- Absence de doublons
- Intégrité des données

#### Sécuriser un fichier GIFT

Applique des mesures de sécurité aux données d'un examen.

```bash
node questionCli.js secure-gift <fichier>
```

#### Sécuriser un fichier vCard

Applique des mesures de sécurité aux données d'une vCard.

```bash
node questionCli.js secure-vcard <fichier>
```

---

### 📊 3.6 Analyse des profils d'examen

#### Générer le profil statistique

Analyse un examen et génère des statistiques sur la répartition des types de questions.

```bash
node questionCli.js generate-profile <fichier-ou-répertoire>
```

**Exemple :**
```bash
node questionCli.js generate-profile ./data
```

**Résultat :**
- Génération d'un graphique Vega-Lite dans `./outputs/`
- Visualisable sur [https://vega.github.io/editor/](https://vega.github.io/editor/)

#### Comparer deux profils

Compare la distribution des types de questions entre deux sources.

```bash
node questionCli.js compare-profiles <fichier1> <fichier2>
```

**Exemple :**
```bash
node questionCli.js compare-profiles ./exports/examen.gift ./data
```

**Utilité :**
- Comparer un examen avec la banque nationale
- Vérifier la cohérence de la distribution
- Obtenir un taux de similarité

---

## 📁 4. Structure des fichiers

```
├── src/cli/data/          # Banque de questions GIFT
├── exports/               # Examens et vCards générés
├── outputs/               # Graphiques Vega-Lite
```

---

## 🧪 5. Tests

Pour exécuter la suite de tests unitaires Jasmine :

```bash
npm test
```

---

## 💡 6. Conseils d'utilisation

### Workflow typique pour créer un examen

1. **Rechercher** des questions pertinentes
   ```bash
   node questionCli.js search data "JavaScript"
   ```

2. **Visualiser** les questions trouvées
   ```bash
   node questionCli.js view data "U3 p12 GR1.2"
   ```

3. **Sélectionner** 15-20 questions
   ```bash
   node questionCli.js select data "U3 p12 GR1.2"
   node questionCli.js select data "U5 p49 GR2.5"
   # ... (continuez jusqu'à 15-20 questions)
   ```

4. **Vérifier** la sélection
   ```bash
   node questionCli.js list
   ```

5. **Exporter** l'examen
   ```bash
   node questionCli.js export ./exports/mon_examen.gift
   ```

6. **Valider** le fichier généré
   ```bash
   node questionCli.js validate ./exports/mon_examen.gift
   ```

7. **Analyser** le profil (optionnel)
   ```bash
   node questionCli.js generate-profile ./exports/mon_examen.gift
   ```

---

## 🆘 7. Support

- **Documentation technique** : Consultez le README.md
- **Code source** : [https://github.com/orgs/ABBAH-GL02/projects/2](https://github.com/orgs/ABBAH-GL02/projects/2)
- **Équipe** : Chef d'équipe Héléna Chevalier

---

## 📝 8. Notes importantes

- L'identifiant des questions suit le format : **Unité → Page → Numéro** (ex: "U5 p49 GR2.5")
- Les examens doivent contenir **entre 15 et 20 questions**
- Les fichiers GIFT sont **compatibles Moodle**
- Les graphiques nécessitent une **visualisation externe** sur Vega Editor

---

*Projet développé dans le cadre du cours GL02 – Fondements de l'ingénierie logicielle*