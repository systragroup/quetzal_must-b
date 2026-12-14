# Quetzal MUST-B

Modèle de transport basé sur [Quetzal](https://github.com/systragroup/quetzal). Ce dépôt contient les entrées du modèle et les notebooks de préparation et d’exécution.

## Prérequis

- Git
- Éditeur de notebook ; la procédure ci-dessous utilise VS Code
- Le dépôt Quetzal cloné à côté de ce dépôt (branche `must-b`), et la procédure d’installation suivie

Sous Windows, deux méthodes d’installation sont possibles :

- **uv — recommandé** : uv gère l’environnement Python 3.12 et les dépendances.
- **Poetry** : nécessite Miniforge ou Anaconda avec Python 3.12.

## Installation

Les deux dépôts doivent être dans le même dossier parent et le dossier Quetzal doit s’appeler `quetzal` :

```text
dossier-de-travail/
├── quetzal/
└── quetzal_must-b/
```

Depuis le dossier parent où les deux dépôts doivent se trouver :

```bash
git clone --branch must-b --single-branch git@github.com:systragroup/quetzal.git quetzal
git clone --branch main --single-branch git@github.com:systragroup/quetzal_must-b.git quetzal_must-b
```

### Méthode recommandée : uv

Depuis la racine de `quetzal_must-b`, exécuter :

```powershell
cd ..\quetzal
$env:UV_PROJECT_ENVIRONMENT = ".venvs\quetzal_env"
uv sync --python 3.12
uv run python -m ipykernel install --user --name=quetzal_env
```

## Lancer le modèle

Ouvrir `notebooks/2_model/00_launcher.ipynb` depuis le dépôt `quetzal_must-b`. Pour que les chemins relatifs fonctionnent, le répertoire de travail doit être `notebooks/2_model`. Dans VS Code, sélectionner le kernel **quetzal_env** dans la liste **Jupyter Kernels**.

Choisir le scénario dans `scenario_list` (par exemple `["base"]`), puis exécuter les cellules des étapes dans l’ordre : `A00_networks.ipynb`, `A01_zones.ipynb`, `A10_pathfinders.ipynb`, `A20_generation_distribution.ipynb` et `A30_modal_split_assignment.ipynb`. Un code retour `0` indique qu’une étape s’est terminée correctement.

## Entrées et sorties

Pour le scénario `base`, l’étape A20 lit `inputs/output_LU/input_Quetzal_0.csv`, au format CSV séparé par `;`. Pour mettre à jour les données LU, remplacer ce fichier en conservant son nom, son séparateur et les colonnes attendues, puis relancer le modèle.

Le vecteur d’accessibilité est créé dans `scenarios/base/outputs/accessibilities.csv`. Il contient les champs `NUM_ZONE` et `ACCESSIBILITY`.