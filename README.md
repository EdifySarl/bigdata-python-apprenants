# Big Data : Python pour l'analyse de données

Supports pratiques de la formation (3 jours). Ce dépôt contient les notebooks et les données des travaux pratiques.

## 1. Télécharger

Copiez ce lien dans le navigateur de votre machine :

```
https://github.com/COMPTE/bigdata-python-apprenants/archive/refs/heads/main.zip
```

Puis faites un clic droit sur le fichier téléchargé, **Extraire tout**, et choisissez un dossier simple, par exemple `C:\formation`.

Autre méthode : sur la page du dépôt, bouton vert **Code**, puis **Download ZIP**.

## 2. Vérifier votre environnement

Ouvrez `00_verification_environnement.ipynb` dans Jupyter et exécutez la cellule (Maj + Entrée).
Lisez le **BILAN** en bas : aucune ligne `[KO]` signifie que tout est prêt.
Les lignes `[ATTENTION]` ne sont pas bloquantes.

Sans Jupyter : `python verifier_environnement.py` dans un terminal.

## 3. Contenu

| Dossier | Jour | Contenu |
|---|---|---|
| `jour1_TP/` | Jour 1 | TP M1 (fichier des naissances), TP M2 (fonctions et tri générique), TP M3 (acquisition de données et moteur de recherche) |
| `jour2_parcours/` | Jour 2 | D1 NumPy, D2 SciPy statistiques, D3 k-means, D4 analyse technique (finance), D5 Matplotlib |
| `jour3_spark/` | Jour 3 | S1 à S5 : découvrir Spark, DataFrames et SQL, MapReduce et partitions, Spark ML, Spark contre pandas |

Chaque dossier contient `notebooks/` (à ouvrir) et `donnees/` (lues par les notebooks).
**Gardez cette organisation** : les notebooks lisent les données avec le chemin `../donnees`.

## 4. Comment travailler

- Ouvrez le notebook du jour dans le dossier `notebooks/`.
- Suivez les étapes dans l'ordre : lisez, copiez le code proposé dans la cellule vide, exécutez avec **Maj + Entrée**, observez.
- Les blocs « Ce qu'il fallait voir » se déplient pour vérifier votre lecture.

## 5. Installation des bibliothèques (si la vérification signale un manque)

```
python -m pip install numpy "pandas<3" scipy matplotlib requests yfinance scikit-learn tensorflow pyspark ipykernel
```

Spark nécessite aussi Java (JDK 17 conseillé).

## Remarques

- Les données de crédit et les séries boursières `SIMU_A`, `SIMU_B`, `SIMU_C` sont **simulées** à des fins pédagogiques.
- L'atelier finance n'est pas un conseil d'investissement.
