# Lab 4 — Maîtriser l'Intégration Continue avec GitHub Actions

Réalisation complète du Lab 4 à partir des consignes originales : application Node.js (`add`, `multiply`), tests unitaires (`node --test`), et workflow GitHub Actions (`.github/workflows/ci.yml`) déclenché sur `push` et `pull_request` vers `main`.

## Résultats et captures

**Figure 01 — Application Node.js et tests locaux.** Vérification de Node.js/npm, génération de `package-lock.json` et exécution réussie de `npm test`.

![Application Node.js et test local](captures/01-app-et-test-local.png)

**Figure 02 — Configuration du workflow `.github/workflows/ci.yml`.** Déclencheurs `push` et `pull_request`, `actions/checkout@v4`, `actions/setup-node@v4` (Node 18 avec cache npm), installation et tests.

![Workflow YAML](captures/02-workflow-yaml.png)

**Figure 03 — Exécution réelle du pipeline GitHub Actions.** Push vers `main` et statut du workflow `CI Pipeline` (run `51985506261`).

![Exécution GitHub Actions](captures/03-github-actions-push.png)

**Figure 04 — Extrait des logs de tests sur le runner Ubuntu.** Confirmation de la réussite des tests unitaires dans GitHub Actions.

![Logs de tests CI](captures/04-logs-tests-ci.png)

## Exécution

```bash
npm install
npm test
```

## Lien du run CI

- Run GitHub Actions : https://github.com/ouiamelmoutfi-lab/Lab-4-Maitriser-l-Integration-Continue-avec-GitHub-Actions/actions/runs/51985506261

## Captures GitHub réelles

**Figure 05 — Page principale du dépôt GitHub.** Dépôt `Lab-4-Maitriser-l-Integration-Continue-avec-GitHub-Actions` avec `.github/workflows/ci.yml` et le code source.

![Dépôt GitHub Lab 4](captures/05-github-repo.png)

**Figure 06 — Onglet GitHub Actions.** Liste des exécutions `CI Pipeline` au vert.

![Onglet Actions Lab 4](captures/07-github-actions.png)

**Figure 07 — Exécution réussie du pipeline CI (`run 51985506261`).**

![Run succès Lab 4](captures/06-github-run-success.png)
