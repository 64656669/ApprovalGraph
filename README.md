# ApprovalGraph

Application web statique pour visualiser un organigramme et le flux d'approbation en 2 étapes (validateur étape 1, validateur étape 2) à partir d'un fichier CSV.

## Déploiement sur Vercel

1. **Option A – Depuis ce dossier**  
   Depuis la racine du projet (`org-approval-web`) :
   ```bash
   npx vercel
   ```
   Suivre les instructions (lien au compte Vercel, nom du projet, etc.).

2. **Option B – Repo Git**  
   Pousser ce dossier dans un dépôt Git (ex. GitHub), puis sur [vercel.com](https://vercel.com) : **Add New Project** → importer le repo → laisser **Root Directory** sur `.` ou pointer vers `org-approval-web` si le repo contient plusieurs dossiers. Vercel détecte un site statique et sert `index.html` à la racine.

## Structure

- `index.html` – Landing : en-tête ApprovalGraph, section « pourquoi », liens vers l’upload.
- `app.html` – Page d’upload CSV + graphe interactif (vis-network).
- `assets/` – Logo du site : déposez votre fichier SVG en **`assets/logo.svg`** (il sera affiché en blanc via CSS ; un logo placeholder est fourni).
- `lib/` – Scripts et styles locaux (vis-network, utils).
- Bootstrap et Papa Parse (app.html) sont chargés via CDN.

## Format CSV

Le fichier CSV doit contenir au minimum :

- **Identifiant utilisateur** – Référence ou nom de chaque personne
- **Société** – Société rattachée à l’utilisateur
- **Validateur étape 1** – Qui valide en première étape (souvent un manager)
- **Validateur étape 2** – Qui valide en deuxième étape (souvent une BU)

Les noms de colonnes peuvent varier ; l’app propose un mapping après chargement du fichier.

## Fonctionnalités

- Upload CSV et mapping des colonnes
- Graphe interactif : employés, BU, sociétés, liens STEP1 / STEP2
- Filtres : regroupement (par BU / par société), filtre par société, filtre « STEP1 inter-société »
- Recherche d’un nœud par nom ou ID
- Mise en évidence du voisinage au clic sur un nœud

## Données

Tout est traité côté client : aucun envoi de données à un serveur. Les fichiers CSV restent sur votre machine.
