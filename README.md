# Atelier : crée une boutique de smartphones

Nous allons mettre en place une boutique en ligne de smartphones, à partir d'une liste de produits contenue dans le fichier [products.json](./data/smartphones/products.json).

![Preview card simple](./preview/overview-top.png)

## Objectif

Vous allez devoir **prendre en main la structure de données**, et **créer dynamiquement les produits dans la page HTML**, en respectant une structure HTML fournie.
Ces produits seront ensuite enrichis d'un élément permettant de les **ajouter aux favoris**, avec un comportement interactif.
Enfin, vous pourrez _ajouter des fonctionnalités avancées de tri, filtrage et recherche._

## Code fourni

### HTML

La structure de la page est déjà présente dans [index.html](./index.html).

Un modèle de carte produit est déjà présent dans le HTML, sous forme de commentaire. Il vous servira de référence pour créer les cartes dynamiquement.


<details>
<summary>Modèle de carte produit</summary>

```html
<article class="product-card">
  <div class="product-image">
    <img src="data/smartphones/media/iphone-5s/thumbnail.webp" alt="iPhone 5s, vue de face">
    <div class="favorite-button-wrapper hidden">
      <button class="favorite-button" type="button" aria-label="Ajouter iPhone 5s aux favoris">
        <i class="fa-regular fa-heart" aria-hidden="true"></i>
        <i class="fa-solid fa-heart hidden" aria-hidden="true"></i>
      </button>
    </div>
  </div>
  <div class="product-info">
    <p class="product-brand">Apple</p>
    <h3>iPhone 5s</h3>
    <p class="product-description">L’iPhone 5s est un smartphone classique, réputé pour son format compact et ses fonctionnalités avancées à sa sortie. Bien qu’il s’agisse d’un modèle ancien, il offre toujours une expérience utilisateur fiable.</p>
    <div class="product-meta flex align-center space-between">
      <span class="product-rating"><i class="fa-solid fa-star" aria-hidden="true"></i> 2,83</span>
      <span class="product-stock">25 en stock</span>
    </div>
    <p class="product-price">199,99 €</p>
  </div>
</article>
```

</details>

### CSS
La feuille de style [style.css](./style.css) contient le style de la page et des cartes produits correspondant à la structure HTML fournie. Vous n'avez pas besoin de le modifier.

### JavaScript
Le code pour charger les données depuis le fichier JSON est déjà fourni dans [script.js](./script.js).
Vous travaillerez dans ce fichier sur un tableau `products`.

```js
const folderName = "smartphones";
let products;
fetch(`data/${folderName}/products.json`).then(res => res.json()).then(data => {
  console.log(data);
  products = data.products;
  // Ecrivez ici le code à exécuter pour afficher les produits dans la page HTML
});
```
Le tableau `products` n'est disponible qu'après la réponse de `fetch`. Écris le code qui l'utilise dans le dernier `.then`, ou appelle depuis cet endroit une fonction qui l'utilise.

## Préparation

1. Acceptez l'assignment pour ajouter le projet à votre github.
2. Prenez connaissance de la structure de [index.html](./index.html) et lancez **Live Server**.
3. Observez la structure de données de [products.json](./data/smartphones/products.json)
4. Ouvrez la console du navigateur (`F12` ou `Ctrl + Shift + J`).
5. Explorez les données de `products` dans la console.
6. Commencez à coder dans `script.js`.

## Réalisation étape par étape

### 1. Créer et insérer une carte produit 
En Javascript, créer une carte produit basique avec les infos essentielles (image, nom, description).
  
![Preview card simple](./preview/card-simple.png)

Pour un produit, vous pouvez créer un élément `<article>` avec la classe `product-card`, et y ajouter les éléments enfants correspondants à la structure HTML ci-dessous.
  ```html
  <article class="product-card">
    <div class="product-image">
      <img src="data/smartphones/media/iphone-5s/thumbnail.webp" alt="iPhone 5s, vue de face">
    </div>
    <div class="product-info">
      <h3>iPhone 5s</h3>
      <p class="product-description">L’iPhone 5s est un smartphone classique, réputé pour son format compact et ses fonctionnalités avancées à sa sortie. Bien qu’il s’agisse d’un modèle ancien, il offre toujours une expérience utilisateur fiable.</p>
    </div>
  </article>
  ```

Créez une fonction `createProductCard(product)` qui prend un objet `product` et retourne un élément `<article>` correspondant à la structure ci-dessus.

Insérez ensuite cette carte dans la section `#productsContainer` de la page HTML.

```html
<section id="productsContainer" class="products flex flex-wrap" aria-label="Liste des smartphones">
  <!-- Les cartes produits seront ajoutées ici par JavaScript -->
</section>
```
### 2. Itérer sur tous les produits

Vous avez ajouté une carte pour un produit. Maintenant, il faut itérer sur tous les produits du tableau `products` et créer une carte pour chacun d'eux.

Utilisez une boucle `forEach` pour parcourir le tableau `products`, et pour chaque produit, appelez la fonction `createProductCard(product)` et insérez la carte dans la section `#productsContainer`.

![Preview card simple](./preview/card-iteration.png)
