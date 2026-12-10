# Cahier de recette

> Un **test de recette** se fait à la main, dans le navigateur, comme le ferait un client.
> On écrit à l'avance ce qu'on fait et ce qu'on doit voir, puis on note le résultat.
> À compléter à chaque sprint : on ajoute des lignes, on ne supprime jamais les anciennes.
> Avant chaque fin de sprint, on **rejoue tous les tests** : si un test qui passait ne passe
> plus, c'est une **régression** à corriger en priorité.

| N° | Sprint | Ce que je fais | Ce que je dois voir | Résultat (date, OK / KO) |
|---|---|---|---|---|
| 1 | 1 | J'ouvre la page d'accueil. | « ✔ Base de données connectée : 9 produits trouvés ». | ok 09/12/2026|
| 2 | 1 | Je clique sur « La carte ». | Les 9 produits s'affichent avec leur prix au format 9,00 €. | ok 09/12/2026|
| 3 | 2 | Je sélectionne un restaurant. | Le restaurant choisi est bien pris en compte. | ok 09/12/2026|
| 4 | 3 | Je choisis le restaurant République et j'ouvre la carte. | Les produits disponibles s'affichent. |ok 09/12/2026 |
| 5 | 3 | J'ajoute un crousty classique avec une première sauce. | Le produit apparaît dans mon panier avec la bonne sauce. | ok 09/12/2026|
| 6 | 3 | J'ajoute un deuxième crousty classique avec une sauce différente. | Le panier affiche deux lignes distinctes pour les deux sauces. | ok 09/12/2026|
| 7 | 3 | J'ajoute un soda. | Le soda apparaît dans une troisième ligne du panier. | ok 09/12/2026|
| 8 | 3 | Je consulte le total du panier. | Le total affiché est de **20,50 €**. |ok 09/12/2026 |
| 9 | 3 | Je clique sur « Retirer » pour supprimer le soda. | Le soda disparaît du panier et le total passe à **18,00 €**. | ok 09/12/2026|
| 10 | 3 | J'ajoute des articles jusqu'à atteindre 10 articles au total. | Le panier accepte les 10 articles. |ok 09/12/2026 |
| 11 | 3 | J'essaie d'ajouter un 11e article. | L'ajout est refusé et un message indique que la limite de 10 articles est atteinte. |ok 09/12/2026 |
| 12 | 3 | Je recharge la page après avoir rempli mon panier. | Le panier et le restaurant choisi sont conservés pendant la session. |ok 09/12/2026 |

## Bilan du sprint 3

- [x] Le panier permet d'ajouter des articles.
- [x] Le total est correctement calculé.
- [x] Il est possible de retirer une ligne du panier.
- [x] La limite de 10 articles est respectée.
- [x] Les 8 tests automatisés du panier sont verts.
- [x] Les tests de recette ont été effectués.

