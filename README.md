# Lab5-node-product-api

**Réalisé par BOUDAD Yasser**

API de gestion de produits développée avec Node.js et Express. Nous avons testé les opérations dans Postman, les réponses d’erreur avec cURL et la documentation interactive dans Swagger UI.

## Installation et lancement

Node.js 18 ou supérieur est requis. Le projet a été vérifié avec Node.js 24.20.0.

```bash
npm ci
npm run dev
```

Le serveur écoute sur le port `3000` par défaut et charge trois produits au démarrage. Les données sont stockées en mémoire et sont réinitialisées au redémarrage.

## Vérifications et captures

### Requêtes dans Postman

![Liste des trois produits, statut 200](Screenshot_20261202_101926.png)

Nous avons demandé la liste des produits dans Postman. La réponse `200 OK` affiche les trois produits chargés au démarrage.

![Consultation du produit 1, statut 200](Screenshot_20261202_101941.png)

La consultation du produit numéro `1` renvoie `200 OK`. Postman affiche la fiche « Laptop Pro » avec son prix et son stock.

![Création du produit 4, statut 201](Screenshot_20261202_102016.png)

Nous avons créé le produit « Écran Samsung » avec un prix de `2500` et un stock de `20`. La réponse `201 Created` indique que le produit a reçu l’identifiant `4`.

![Remplacement des champs du produit 4 avec PUT, statut 200](Screenshot_20261202_102226.png)

Nous avons remplacé le nom, le prix et le stock du produit `4`. La réponse `200 OK` affiche « Écran Samsung Pro », un prix de `2800` et un stock de `15`.

![Modification du prix du produit 4 avec PATCH, statut 200](Screenshot_20261202_102249.png)

Pour tester une modification partielle, nous avons envoyé uniquement le nouveau prix du produit `4`. La réponse `200 OK` montre que le prix est passé de `2800` à `2600`.

![Suppression du produit 4, statut 204](Screenshot_20261202_102306.png)

Nous avons supprimé le produit `4`. Postman affiche `204 No Content` avec un corps de réponse vide.

### Tests avec cURL

![Résultats des quatre tests d’erreur dans le terminal](Screenshot_20261202_105329.png)

Dans le terminal, l’identifiant `1abc` et la tentative de création avec un nom vide, un prix négatif et un stock manquant donnent `400`. La recherche du produit `999` et la requête vers une adresse inconnue donnent `404`.

### Documentation Swagger

La documentation se consulte dans [Swagger UI](http://localhost:3000/api-docs/) ou au [format OpenAPI JSON](http://localhost:3000/api-docs.json).

![Les six opérations regroupées sous Products après l’ajout des annotations](Screenshot_20261202_105430.png)

Après l’ajout des annotations et la régénération de la documentation, Swagger UI regroupe les six opérations sous **Products** et affiche un résumé pour chacune.

![Exécution de GET dans Swagger UI avec une réponse 200 et trois produits](Screenshot_20261202_105451.png)

Nous avons utilisé **Try it out → Execute** pour demander la liste depuis Swagger UI. La réponse `200 OK` affiche les trois produits au format JSON.
