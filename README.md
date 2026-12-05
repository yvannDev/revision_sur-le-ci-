# Exercice pratique : GitHub Actions (CI/CD multi-environnements)

Projet : `nextjs-ci-demo` (Next.js + TypeScript + Tailwind CSS)
Objectif : réviser GitHub Actions avec 3 workflows (dev, staging, prod), chacun lié à son propre environnement GitHub et à sa propre branche.

---

## 1. Vue d'ensemble

| Workflow | Fichier | Branche déclencheuse | Environnement GitHub | Nombre de jobs |
|---|---|---|---|---|
| Deploy Dev | `.github/workflows/dev.yml` | `dev` | `dev` | 5 |
| Deploy Staging | `.github/workflows/staging.yml` | `staging` | `staging` | 7 |
| Deploy Prod | `.github/workflows/prod.yml` | `master2` | `prod` | 10 |

Le code monte de branche en branche :

```
dev  ──>  staging  ──>  master2 (prod)
```

Chaque workflow se déclenche aussi à la main (`workflow_dispatch`), pratique pour relancer un déploiement sans nouveau commit.

---

## 2. Les environnements GitHub

Les trois environnements (`dev`, `staging`, `prod`) ont les **mêmes noms** de secrets et de variables, mais des **valeurs différentes**. Le workflow écrit toujours `secrets.SSH_HOST` : GitHub fournit la valeur de l'environnement ciblé par le job (`environment: dev`, `staging` ou `prod`).

| Nom | Type | Rôle |
|---|---|---|
| `SSH_HOST` | Secret | Adresse du serveur cible |
| `SSH_USER` | Secret | Utilisateur SSH |
| `SSH_PRIVATE_KEY` | Secret | Clé privée SSH |
| `DEPLOY_PATH` | Variable | Dossier de déploiement sur le serveur |
| `NEXT_PUBLIC_APP_ENV` | Variable | Nom de l'environnement (`dev`, `staging`, `prod`) |

Secret ou variable ? Les **secrets** sont masqués dans les logs. Les **variables** sont visibles. On met en secret tout ce qui est sensible (accès au serveur), et en variable ce qui ne l'est pas (chemins, nom de l'environnement).

---

## 3. Workflow `dev.yml` (5 jobs)

**Rôle du workflow :** valider rapidement le code et le déployer sur le serveur de développement, à chaque push sur `dev`.

```
lint ─────┐
          ├──> build ──> deploy ──> notify
typecheck ┘
```

| # | Job | Rôle | Dépend de |
|---|---|---|---|
| 1 | `lint` | Vérifier la qualité et le style du code avec ESLint | rien (parallèle) |
| 2 | `typecheck` | Vérifier l'absence d'erreurs de types TypeScript | rien (parallèle) |
| 3 | `build` | Construire l'application Next.js | `lint`, `typecheck` |
| 4 | `deploy` | Déployer sur le serveur dev (simulé), avec l'environnement `dev` | `build` |
| 5 | `notify` | Afficher le résultat du déploiement, même en cas d'échec (`if: always()`) | `deploy` |

Particularité : `concurrency` avec `cancel-in-progress: true`. Si tu pousses deux fois de suite, le premier workflow est annulé et seul le dernier compte. C'est acceptable en dev.

---

## 4. Workflow `staging.yml` (7 jobs)

**Rôle du workflow :** valider plus en profondeur (sécurité, test après déploiement) avant d'envoyer le code vers la production. Se déclenche à chaque push sur `staging`.

```
lint ──────┐
typecheck ─┼──> build ──> deploy ──> smoke-test ──> notify
audit ─────┘
```

| # | Job | Rôle | Dépend de |
|---|---|---|---|
| 1 | `lint` | Vérifier la qualité et le style du code avec ESLint | rien (parallèle) |
| 2 | `typecheck` | Vérifier l'absence d'erreurs de types TypeScript | rien (parallèle) |
| 3 | `audit` | Détecter les failles de sécurité connues dans les dépendances de production (`npm audit`, gravité `high` ou plus) | rien (parallèle) |
| 4 | `build` | Construire l'application Next.js | `lint`, `typecheck`, `audit` |
| 5 | `deploy` | Déployer sur le serveur staging (simulé), avec l'environnement `staging` | `build` |
| 6 | `smoke-test` | Vérifier que l'application répond après le déploiement (simulé) | `deploy` |
| 7 | `notify` | Afficher le résultat de `deploy` et `smoke-test`, même en cas d'échec | `deploy`, `smoke-test` |

Particularité : `concurrency` avec `cancel-in-progress: false`. Un déploiement staging déjà en cours n'est jamais interrompu : le suivant attend son tour.

---

## 5. Workflow `prod.yml` (10 jobs)

**Rôle du workflow :** déployer en production avec Docker et Docker Compose, avec un retour en arrière automatique si le déploiement échoue. Se déclenche à chaque push sur `master2`.

```
lint ──────┐
typecheck ─┼─> build ─┬─> docker-build ──────┐
audit ─────┘          └─> compose-validate ──┴─> deploy ─> smoke-test ─┬─> rollback (si échec)
                                                                       └─> notify
```

| # | Job | Rôle | Dépend de |
|---|---|---|---|
| 1 | `lint` | Vérifier la qualité et le style du code avec ESLint | rien (parallèle) |
| 2 | `typecheck` | Vérifier l'absence d'erreurs de types TypeScript | rien (parallèle) |
| 3 | `audit` | Détecter les failles de sécurité dans les dépendances de production | rien (parallèle) |
| 4 | `build` | Vérifier que l'application Next.js se construit | `lint`, `typecheck`, `audit` |
| 5 | `docker-build` | Construire l'image Docker, taguée avec le SHA du commit (publication simulée) | `build` |
| 6 | `compose-validate` | Valider le fichier `docker-compose.yml` sans rien démarrer (`docker compose config`) | `build` |
| 7 | `deploy` | Déployer avec Docker Compose (simulé), avec l'environnement `prod` | `docker-build`, `compose-validate` |
| 8 | `smoke-test` | Vérifier que l'application répond après le déploiement (simulé) | `deploy` |
| 9 | `rollback` | Revenir à la version précédente, uniquement si un job a échoué (`if: failure()`) | `deploy`, `smoke-test` |
| 10 | `notify` | Afficher le résultat de `deploy`, `smoke-test` et `rollback`, dans tous les cas (`if: always()`) | `deploy`, `smoke-test`, `rollback` |

Prérequis : un `Dockerfile` et un `docker-compose.yml` à la racine du projet, sinon `docker-build` et `compose-validate` échouent.

Particularité : `docker-build` et `compose-validate` tournent **en parallèle**, puis `deploy` attend les deux. `rollback` est ignoré (`skipped`) quand tout réussit.

---

## 6. Notions à retenir

| Notion | Ce qu'elle fait |
|---|---|
| `on: push: branches` | Déclenche le workflow quand on pousse sur la branche indiquée |
| `workflow_dispatch` | Permet de lancer le workflow à la main (onglet Actions > Run workflow) |
| `permissions: contents: read` | Donne au workflow le minimum de droits sur le dépôt |
| `concurrency` | Évite que deux déploiements du même environnement tournent en même temps |
| `needs` | Crée l'ordre entre les jobs : sans `needs`, les jobs partent en parallèle |
| `environment` | Donne accès aux secrets et variables de l'environnement GitHub choisi |
| `secrets.X` / `vars.X` | Lit un secret / une variable de l'environnement |
| `if: always()` | Le job tourne dans tous les cas, même si un job précédent a échoué |
| `if: failure()` | Le job tourne seulement si un job précédent a échoué |
| `needs.<job>.result` | Résultat d'un job : `success`, `failure`, `skipped` ou `cancelled` |
| `npm ci` | Installation propre et reproductible, basée sur `package-lock.json` |
| `cache: npm` | Met en cache les dépendances pour accélérer les jobs suivants |

---

## 7. Erreurs rencontrées pendant l'exercice

**1. `Nested mappings are not allowed in compact mappings` (YAML)**
- Cause : une commande `run: echo "Résultat : ..."` contient `" : "` (deux-points suivis d'un espace), et YAML y voit un second `clé: valeur`.
- Solution : écrire la commande avec `run: |` sur la ligne d'après.

**2. `Cannot find name 'LayoutProps'` dans `typecheck`**
- Cause : `LayoutProps` est un type généré par Next.js dans `.next/types`. En local il existe grâce au build, mais sur GitHub le dossier `.next` n'existe pas encore au moment du `tsc`.
- Solution : ajouter l'étape `npx next typegen` avant `npx tsc --noEmit` dans le job `typecheck` des trois workflows.

**3. Les workflows `staging` et `prod` ne se lançaient pas**
- Cause : ils avaient un déclencheur manuel ou par tag, alors que seul `dev.yml` se déclenchait sur un push de la branche.
- Solution : une branche par environnement (`dev`, `staging`, `master2`), et le bon bloc `on:` dans chaque fichier. Les fichiers de workflow doivent exister sur chaque branche.

---

## 8. Pour aller plus loin

- Remplacer les `echo` de simulation par un vrai déploiement SSH.
- Activer **Required reviewers** sur l'environnement `prod`, pour qu'un humain valide chaque déploiement en production.
- Ajouter un job de tests (Jest ou Vitest) en parallèle de `lint` et `typecheck`.
- Protéger les branches `staging` et `master2` (Settings > Branches), pour n'accepter que des merges via pull request.
