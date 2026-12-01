# Journal de bord du binôme

<!--
Mode d'emploi (à garder en tête du fichier) :
- Une entrée par séance (et par session de travail importante hors séance), la plus récente en bas.
- 3 à 5 lignes : qui a piloté, ce qui a été fait, ce qui a bloqué ou ce qui a été appris,
  la prochaine étape. Pas de roman : c'est un outil de pilotage, pas un rapport.
- Titre d'entrée au format exact « ## S<n> — AAAA-MM-JJ — <sujet> » (date réelle) :
  le pré-contrôle de rendu (make check-m10) compte les entrées datées.
- Liez les PR, issues et ADR (#12, docs/adr/0003-...). Les problèmes non résolus restent
  visibles : c'est précisément ce qui aide l'enseignant à vous débloquer.
- L'entrée d'exemple ci-dessous (date AAAA-MM-JJ) n'est pas comptée ; supprimez-la
  quand vous aurez écrit la vôtre.
-->

**Binôme :** [À compléter : @pseudo-github-1 (Prénom Nom), @pseudo-github-2 (Prénom Nom)]
**Repo :** [À compléter : https://github.com/VOTRE_USER/mlops-cours-2026]
**Dataset :** [À compléter : german-credit (fil rouge) ou nom du dataset validé + lien de l'issue]
**Extensions :** [À compléter à la S8 : @pseudo-1 → ext/<nom> · @pseudo-2 → ext/<nom>]

## S0 — AAAA-MM-JJ — Exemple d'entrée (à supprimer)

- **Pilote / copilote :** @alice / @bob
- **Fait :** Lab 1 étapes 1 à 5 ; `dvc push` OK ; premier run MLflow dans l'expérience `scoring` (#3).
- **Bloqué / appris :** `dvc push` refusé (identifiants absents de `.dvc/config.local`, corrigé).
- **Prochaine étape :** Bob pilote le Lab 1 étapes 6-8 ; ouvrir l'ADR 0001 (métrique de promotion).

<!-- Vos entrées commencent ici. Modèle :

## S1 — AAAA-MM-JJ — Lab 0 : setup

- **Pilote / copilote :**
- **Fait :**
- **Bloqué / appris :**
- **Prochaine étape :**

-->

## S1 — 2026-12-01 — Lab 0 : setup

- **Pilote :** @zidoussama.
- **Fait :** dépendances synchronisées avec `uv sync --locked`. Le run MLflow `hello-mlops` et son artefact `hello.txt` sont accessibles. Le fichier de test DVC est lisible dans SeaweedFS.
- **Appris :** les port-forwards doivent cibler le bon service Kubernetes. Relancer `make pf` au début de la séance.
- **Prochaine étape :** versionner les données du projet et configurer le remote DVC du Lab 1.

## S2 — 2026-12-01 — Lab 1 : versionnement

- **Pilote :** @zidoussama.
- **Fait :** pipeline DVC synchronisé avec SeaweedFS, 22 essais MLflow et trois versions dans le registre. Le modèle du pipeline (`@champion`) atteint un ROC AUC de 0.8094 et un coût métier de 108.
- **Appris :** le modèle naïf reste sous le seuil de promotion. Feast retrouve les 20 mêmes features en lecture hors ligne et en ligne.
- **Prochaine étape :** orchestrer le pipeline de scoring dans le Lab 2.
