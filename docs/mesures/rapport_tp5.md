# Rapport de mesures · TP5

Auteur : Khalid Hamouchi · Date : 2026-12-21 · dell laltitude 5530 : Windows, Python 3.15

## 1. Prédictions (écrites AVANT de lancer le script, IA éteinte)

| Opération | Complexité prédite | Temps prédit pour n = 100 000 si n = 1 000 prend 1 unité |
|---|---|---|
| Filtre linéaire d'une fourchette de prix | O(n) | ~100 unités |
| Recherche dans l'arbre binaire (prix aléatoires) | O(log n + k) | ~1,5 à 2 unités (h ≈ log₂(n) croît très peu) |
| Liste triée + bisect | O(log n + k) | ~1,5 à 2 unités |
| Construction de l'arbre avec des prix déjà triés | O(n²) | doubler n multiplie le temps par **4** |

## 2. Mesures

Résultats obtenus avec `python -m mesures.bench_tp5` (médiane de 5 séries, 20 fourchettes par série) :

| n | hauteur de l'arbre | linéaire (ms) | arbre (ms) | bisect (ms) |
|---:|---:|---:|---:|---:|
| 1 000 | 23 | 0.0791 | 0.0029 | 0.0008 |
| 10 000 | 30 | 1.0824 | 0.0029 | 0.0011 |
| 100 000 | 39 | 9.5671 | 0.0030 | 0.0014 |

**Arbre dégénéré (prix insérés dans l'ordre croissant) :**

| n | hauteur | temps de construction (ms) |
|---:|---:|---:|
| 1 000 | 1 000 | 66.3 |
| 2 000 | 2 000 | 245.5 |
| 4 000 | 4 000 | 1 072.4 |

![Courbe temps = f(n)](courbe_tp5.png)

## 3. Interprétation

1. **Concordance prédictions / mesures :** les mesures confirment les complexités attendues :
   - **Filtre linéaire (`O(n)`)** : passe de 0,0791 ms à 1,0824 ms (× 13,7) puis 9,5671 ms (× 8,8), soit **× 121** entre 1 000 et 100 000 produits (très proche du × 100 prédit).
   - **Arbre binaire (`O(h + k)`)** : la hauteur reste faible (`23 → 30 → 39`) et le temps par requête reste quasi constant (`0,0029 → 0,0030 ms`, soit **× 1,03**). À `n = 100 000`, l'arbre est **~3 190 fois plus rapide** que le filtre linéaire.
   - **Liste triée + `bisect` (`O(log n + k)`)** : passe de 0,0008 ms à 0,0014 ms (**× 1,75** pour × 100 en taille), soit **~6 830 fois plus rapide** que le filtre linéaire à `n = 100 000`.
   - **Arbre dégénéré (`O(n²)`)** : quand `n` double (`1 000 → 2 000 → 4 000`), la hauteur vaut `h = n` et le temps est multiplié par **× 3,7** puis **× 4,4** (× 16,2 entre 1 000 et 4 000, très proche de `4² = 16`).
2. **Écarts et constantes observés :** le facteur × 121 (au lieu de × 100) sur la recherche linéaire s'explique par les défauts de cache mémoire lorsque 100 000 objets `ProduitEnStock` et leurs `Decimal` ne tiennent plus dans le cache L2/L3, ainsi que par le coût des comparaisons `Decimal` en Python. De même, `bisect` est environ **2 fois plus rapide** que notre `ArbrePrix` malgré une complexité asymptotique similaire (`O(log n + k)`), car `bisect` est implémenté en C dans la bibliothèque standard et profite d'un tableau contigu en mémoire (meilleure localité de cache qu'un parcours de nœuds liés par pointeurs).
3. **Recommandation pour SoukConnect (« produits entre 100 et 300 DH ») :** pour un catalogue consulté très souvent et modifié rarement, une liste triée + `bisect` est très efficace. En revanche, dès que les coopératives ajoutent ou modifient des prix en continu (où réinsérer dans une liste triée coûte `O(n)`), il faut utiliser un **arbre de recherche équilibré** (AVL, rouge-noir ou index B-tree en base de données), **à la condition indispensable qu'il reste équilibré** afin d'éviter la dégénérescence `h = n` observée dans la mesure précédente.