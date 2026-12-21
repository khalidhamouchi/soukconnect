# Prédictions · TP4 (IA éteinte)

| Besoin de SoukConnect | Structure choisie | Opération dominante | Complexité prédite |
|---|---|---|---|
| Annuler la dernière modification du panier | Pile (LIFO) | `empiler` / `depiler` (`append` / `pop`) | O(1) |
| Préparer les commandes dans l'ordre d'arrivée | File (FIFO / `deque`) | `enfiler` / `defiler` (`append` / `popleft`) | O(1) |
| Retrouver un produit par sa référence (SKU) | Table de hachage (`dict`) | Recherche par clé (`dict[sku]`) | O(1) en moyenne |
| Retirer le premier élément d'une liste Python (`list.pop(0)`) | — | Suppression en tête (décalage des éléments) | O(n) |

Prédiction : si la recherche linéaire prend 1 unité pour 1 000 produits, elle prendra **100** unités pour 100 000.

## Mesures obtenues (`python -m mesures.mesure_tp4`)

| n | linéaire (ms) | index (ms) | `pop(0)` (ms) | `popleft` (ms) |
|---:|---:|---:|---:|---:|
| 1 000 | 0.03797 | 0.00009 | 0.08520 | 0.02780 |
| 10 000 | 0.67013 | 0.00017 | 22.04970 | 0.62080 |
| 100 000 | 6.24786 | 0.00016 | 1025.81460 | 5.44290 |

## Interprétation

- **Quand `n` est multiplié par 10** (notamment de 10 000 à 100 000) :
  - **Recherche linéaire (`O(n)`)** : passe de 0,67 ms à 6,25 ms (**× 9,3**, proche du × 10 attendu ; de 1 000 à 100 000, × 165 au lieu de × 100 à cause des défauts de cache mémoire). Conforme à la prédiction linéaire.
  - **Index `dict` (`O(1)` en moyenne)** : reste quasiment constant (~0,00016 ms). À `n = 100 000`, l'index est **~39 000 fois plus rapide** que la recherche linéaire.
  - **`deque.popleft()` sur `n` éléments (`O(n)` au total)** : passe de 0,62 ms à 5,44 ms (**× 8,8**, croissance linéaire car chaque `popleft()` coûte `O(1)`).
  - **`list.pop(0)` sur `n` éléments (`O(n²)` au total)** : passe de 0,085 ms à 22,05 ms puis **1 025,8 ms** (plus d'1 seconde : multiplié par **~12 000** quand `n` est multiplié par 100, conforme à `100² = 10 000`).
- **Pourquoi vider une liste avec `pop(0)` est si lent alors qu'un seul `pop(0)` semble instantané ?**
  Un seul `list.pop(0)` décale en mémoire tous les éléments restants vers la gauche (`O(n)`), ce qui prend quelques microsecondes pour un appel isolé. Mais répété `n` fois dans une boucle `while liste:`, le nombre total de décalages vaut `(n − 1) + (n − 2) + … + 1 = n(n − 1) / 2`, soit une complexité globale **quadratique `O(n²)`** (~5 milliards de décalages pour 100 000 éléments), alors que `deque.popleft()` ne décale rien (`O(n)` au total).