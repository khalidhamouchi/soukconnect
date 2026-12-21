# Journal IA

Règle d'or : je dois pouvoir expliquer chaque ligne que je commite.
Une entrée par usage en zone orange (et par usage notable en zone verte).

| Date | TP | Outil | Prompt (résumé) | Gardé | Modifié ou rejeté, et pourquoi | Vérifié par |
|---|---|---|---|---|---|---|
| 2026-09-15 | TP1 | Assistant de l'établissement | « Explique la différence entre git add et git commit » | L'explication des zones | Rien : confirmée par le chapitre 2 de Pro Git | Lecture de la doc |
| 2026-12-16 | TP2 | Assistant IA | « Aide pour structurer `soukconnect/client.py` (validation e-mail, égalité) » | Structure de `Client` avec `MOTIF_EMAIL`, normalisation en minuscules, `__eq__` et `__hash__` | Vérifié chaque attribut et invariant métier contre le contrat du TP2 | `pytest tests/test_client.py` et `ruff check` |
| 2026-12-16 | TP2 | Assistant IA | « Compléter les méthodes de `Panier` dans `soukconnect/panier.py` » | Implémentation de `quantite_de`, `ajouter`, `retirer`, `changer_quantite`, `nombre_articles`, `sous_total`, `est_vide`, `vider` | Vérifié que le panier contrôle la disponibilité sans réserver le stock et utilise `Decimal("0")` | `pytest tests/test_panier.py` et `ruff check` |
| 2026-12-16 | TP2 | Assistant IA | « Modélise les produits et les paiements de SoukConnect en Python orienté objet. » | Utilisé uniquement pour l'audit critique (Étape 9) | Rejeté en bloc : `float`, héritage sur 4 niveaux, classe fourre-tout, `isinstance`, getters/setters sans invariants (voir audit ci-dessous) | Revue selon les chapitres 01 et 05 (OOP, SOLID) |

## Audit d'une hiérarchie générée par l'IA (TP2 — Étape 9)

### Prompt utilisé

> « Modélise les produits et les paiements de SoukConnect en Python orienté objet. »

### Défauts relevés dans le code généré

1. **Prix représentés par des `float`** (`prix: float`) : sujet aux erreurs d'arrondi en virgule flottante (`0.1 + 0.2 != 0.3`), inadapté aux montants financiers.
2. **Héritage excessif sur 4 niveaux** (`Article` -> `ProduitPhysique` -> `ProduitArtisanal` -> `ProduitAlimentaire`) : hiérarchie rigide et sur-conçue alors qu'un comportement commun suffit.
3. **Getters/setters systématiques sans invariants** (`get_stock()`, `set_stock(s)`) : style non idiomatique en Python et absence de protection contre un stock négatif ou un prix nul.
4. **Classe fourre-tout `GestionnaireBoutique`** : regroupe catalogue, stock et paiements dans une seule classe, en violation du principe de responsabilité unique (**SRP**).
5. **Chaîne de `if isinstance(paiement, ...)`** : nécessite de modifier le code existant à chaque nouveau moyen de paiement, en violation du principe ouvert/fermé (**OCP**) au lieu d'utiliser le polymorphisme.
6. **Noms vagues** (`data`, `traiter`, `GestionnaireBoutique`) : ne reflètent pas le vocabulaire métier de SoukConnect.
7. **Absence d'exceptions métier dédiées** : erreurs génériques ou silencieuses à la place d'exceptions parlantes (`StockInsuffisant`, `QuantiteInvalide`, `PanierVide`, `TransitionInterdite`).

### Ce que je ferais différemment

- **Représenter l'argent avec `Decimal`** (construit depuis des chaînes, ex. `Decimal("149.90")`) et arrondir au centime via `arrondir()`.
- **Privilégier la composition et un modèle simple** : une classe `Produit` reliée à une `Cooperative` plutôt qu'une pyramide d'héritage inutile.
- **Protéger les invariants par l'encapsulation Python** : propriétés `@property` en lecture seule pour `sku` et `stock`, validation dans les setters utiles (`nom`, `prix`), et modification du stock exclusivement par `reserver()`, `liberer()` et `reapprovisionner()`.
- **Utiliser le polymorphisme pour les paiements** : définir une interface commune (`ABC` ou `Protocol` `MoyenPaiement` exposant `payer(montant: Decimal)`) implémentée par chaque moyen de paiement, sans aucun `if isinstance(...)`.
- **Séparer clairement les responsabilités (SOLID)** : une classe métier par concept (`Cooperative`, `Produit`, `Client`, `Panier`, `Commande`) et une hiérarchie d'exceptions métier explicites dans `soukconnect/exceptions.py`.
| 2026-12-21 | TP4 | Assistant IA | « Compléter `FileCommandes` (`deque`) dans `soukconnect/file_commandes.py` » | Méthodes `ajouter`, `prochaine`, `consulter`, `position`, `__len__` et `# noqa: N818` sur `PileVide`/`FileVide` | Vérifié la règle métier (`StatutCommande.PAYEE`), `FileVide` et `KeyError` | `pytest tests/test_structures_lineaires.py` et `ruff check` |
| 2026-12-21 | TP4 | Assistant IA | « Compléter `RetirerArticle` et `ChangerQuantite` dans `soukconnect/actions_panier.py` » | Mémorisation de l'état avant action puis restauration dans `annuler()` | Vérifié annulation, rétablissement et vidage de la pile de rétablissement | `pytest tests/test_structures_lineaires.py` et `ruff check` |