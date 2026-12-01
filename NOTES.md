# Mes notes du cours MLOps

## Reproduire le projet (Lab 1)

Depuis un nouveau clone, copiez `.env.example` vers `.env`, lancez
`make up`, `make pf` et `uv sync --locked`, puis chargez l’environnement.

```bash
source .venv/bin/activate
set -a && source .env && set +a
dvc remote modify --local storage access_key_id "$AWS_ACCESS_KEY_ID"
dvc remote modify --local storage secret_access_key "$AWS_SECRET_ACCESS_KEY"
```

- Même cluster avec un remote déjà rempli : `dvc pull` puis `dvc repro`.
  Les quatre étapes doivent être à jour.
- Autre cluster avec un remote vide : `dvc repro` puis `dvc push`.
  `dvc metrics diff --all` permet de vérifier les métriques. Conservez le
  `dvc.lock` versionné, car le modèle recalculé contient un nouvel identifiant de run.
- Pour recréer le registre MLflow, exécutez `python -m src.grid_search`, puis
  `python -m src.promote` et `python -m src.promote --filter "params.model = 'dummy'"`.
  Après `dvc repro --force`, enregistrez le modèle du pipeline avec
  `python -m src.promote --filter "tags.launched_by = 'dvc'"`.
- Pour recréer le feature store, lancez
  `(cd features && feast apply && feast materialize-incremental "$(date -u +%Y-%m-%dT%H:%M:%S)")`.
