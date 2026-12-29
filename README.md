# Mini-boutique React (`boutique-react`)

Application web de mini-boutique permettant de parcourir un catalogue de produits, de filtrer par recherche ou catégorie et de gérer un panier d'achat, réalisée avec React et TypeScript (Atelier 2).

## Installation et lancement

```bash
npm install
npm run dev
```

## Comparaison entre l'Atelier 1 et l'Atelier 2

### 1. Combien de fois écriviez-vous `afficherPanier()` ou `afficherCatalogue()` dans l'atelier 1 ? Et dans l'atelier 2 ?
* **Dans l'atelier 1** : Il fallait les appeler manuellement plusieurs fois dans `main.ts` (au chargement initial de la page, après chaque ajout au panier, après chaque retrait d'un article, à chaque frappe dans la barre de recherche et à chaque changement de catégorie).
* **Dans l'atelier 2** : **Zéro fois.** On modifie uniquement l'état (`setPanier`, `setRecherche`, `setCategorie`) et React se charge automatiquement de réafficher les composants concernés.

### 2. Quels fichiers sont identiques dans les deux ateliers ? Pourquoi ?
Les fichiers **`types.ts`**, **`catalogue.ts`**, **`outils.ts`**, **`panier.ts`** (ainsi que le style CSS dans `index.css`) sont identiques. Ils ne contiennent aucune instruction liée au DOM (`document.querySelector`, `createElement`, `textContent`) : ce sont uniquement des définitions de types, des données et des fonctions pures en TypeScript, totalement indépendantes de l'outil utilisé pour l'affichage.

### 3. Citez un avantage de React que vous avez ressenti, et une difficulté.
* **Avantage** : Le découpage en composants indépendants (`Entete`, `BarreFiltres`, `Catalogue`, `CarteProduit`, `Panier`) rend le code beaucoup plus clair, et la mise à jour automatique de l'interface dès qu'un état change évite les oublis d'actualisation.
* **Difficulté** : Bien suivre le chemin des *props* et des fonctions *callbacks* entre le composant parent (`App`) et les composants enfants tout en respectant le typage strict de TypeScript.
