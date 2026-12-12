---
statut: actif
verifie_le: 2026-11-20
sources:
  - rhDemo/scripts/release.sh
  - rhDemo/pom.xml
---

# Procédure standard : PR `evolutions-post-1.1.7` -> `master`, release `1.1.8-RELEASE`, tag, puis retour en `-SNAPSHOT`

Contexte (modifier les versions par remplacement global):

- Branche source (exemple) : `evolutions-post-1.1.7`
- Branche cible : `master`
- Tag Git (exemple) : `1.1.8-RELEASE`
- Après la release, `master` repasse en `-SNAPSHOT`

## Prérequis

- chaine CI/CD complète au vert avec options sonarqube et selenium
- CHANGELOG.md racine mis à jour pour la nouvelle version (section « en cours » renommée avec le numéro de version)

---

## Étapes automatisées vs manuelles

| Étape | Outil | Description |
| ----- | ----- | ----------- |
| Sync + align master + bump RELEASE + push | `release.sh pre-merge` | Automatisé |
| Squash merge signé | `git` local | **Manuel** (nécessite clé GPG/SSH locale) |
| Tag + push tag + bump SNAPSHOT + push | `release.sh post-merge` | Automatisé |

Script : [`rhDemo/scripts/release.sh`](../scripts/release.sh)

---

## 1) Préparer la branche (automatisé)

```bash
cd <racine du dépôt>
rhDemo/scripts/release.sh pre-merge 1.1.8-RELEASE evolutions-post-1.1.7
```

Le script effectue dans l'ordre :

1. Vérifie que le répertoire de travail est propre
2. Bascule sur la branche si nécessaire
3. `git pull --rebase=merges origin evolutions-post-1.1.7` (conserve un merge de master déjà fait en local)
4. `git fetch origin && git merge origin/master` (alignement avec master)
5. Bumpe les 3 `pom.xml` : `1.1.8-SNAPSHOT` → `1.1.8-RELEASE`
6. Commit `chore(release): passage à la version 1.1.8-RELEASE`
7. Push

> Si des conflits surviennent à l'étape 4, le script s'arrête avec les instructions pour les résoudre manuellement. Après `git merge --continue`, relancer le script en entier : l'étape 3 garde le merge résolu et l'étape 4 trouve master déjà fusionné. Pousser la branche avant la relance évite d'avoir à refaire le merge si `origin` a avancé entre-temps.

---

## 2) Vérifier la CI et ouvrir la PR sur Codeberg

- Attendre que le **statut de commit Jenkins CI** soit vert sur Codeberg
- Créer la PR : `evolutions-post-1.1.7` → `master`
- Faire relire la PR (checks, conventions, etc.)

---

## 3) Merger en squash signé en local (manuel)

> Seule étape qui reste manuelle : le squash merge signé requiert la clé GPG/SSH locale.
> Ne pas utiliser le bouton Merge de l'interface Codeberg.

```bash
git fetch origin
git checkout master
git merge --squash origin/evolutions-post-1.1.7
git commit -S -m "release: merge evolutions-post-1.1.7" -m "$(cat .git/SQUASH_MSG)"
git push origin master
```

> `-m "$(cat .git/SQUASH_MSG)"` reprend dans le corps du commit la liste des commits squashés
> (générée automatiquement par `git merge --squash` dans `.git/SQUASH_MSG`) — sans ça, un `-m`
> unique écrase ce template et le détail des commits d'origine est perdu.

---

## 4) Tagger et repasser en SNAPSHOT (automatisé)

```bash
cd <racine du dépôt>
rhDemo/scripts/release.sh post-merge 1.1.8-RELEASE 1.1.9-SNAPSHOT
```

Le script effectue dans l'ordre :

1. Vérifie que le répertoire de travail est propre et que la branche est `master`
2. `git pull origin master`
3. Contrôle que `pom.xml` est bien en `1.1.8-RELEASE` (cohérence avec le squash merge)
4. `git tag -a 1.1.8-RELEASE -m "Release 1.1.8-RELEASE"`
5. `git push origin 1.1.8-RELEASE`
6. Bumpe les 3 `pom.xml` : `1.1.8-RELEASE` → `1.1.9-SNAPSHOT`
7. Met à jour `jenkins-casc.yaml` : branche CI/CD → `evolutions-post-1.1.8` (RHDemo-CI, RHDemo-CD et RHDemo-Renovate — un seul pattern générique couvre les 3 jobs)
8. Met à jour `Jenkinsfile-Renovate` (`BASE_BRANCH`) et `renovate.json` (`baseBranchPatterns`) → `evolutions-post-1.1.8`
9. Commit `chore: retour à 1.1.9-SNAPSHOT après 1.1.8-RELEASE`
10. Push

> ⚠️ Après le bump, le polling Git de `RHDemo-CI` reste ancré sur l'ancienne branche (le plugin Git
> compare au dernier `BuildData` enregistré, pas au `BranchSpec` courant) tant qu'aucun build n'a
> tourné sur la nouvelle branche — les polls suivants concluent alors « aucun changement » même après
> des merges Renovate. Lancer un **Build Now** manuel sur `RHDemo-CI` une fois l'étape 5 faite.

> ⚠️ Le Jenkins en cours d'exécution ne voit pas seul la nouvelle branche des jobs : recharger la
> configuration (Manage Jenkins → Configuration as Code → « Reload existing configuration ») avant
> le **Build Now** ci-dessus. Le dossier `infra/jenkins-docker/casc/` est monté en entier pour que
> le fichier modifié soit visible du conteneur.

---

## 5) Créer la branche d'évolution suivante

Le script affiche la commande à la fin, exemple :

```bash
git checkout -b evolutions-post-1.1.8
git push origin evolutions-post-1.1.8
```

La copie de travail du poste Jenkins doit rester sur cette nouvelle branche : `start-jenkins.sh` y lit `plugins.txt` et le dossier `casc/`. Elle part de `master`, qui a le même `plugins.txt` que l'ancienne branche d'évolution : aucun plugin n'est réinstallé. Si le script doit réinstaller les plugins alors que la copie de travail est sur une autre branche que celle des jobs, il demande confirmation ([infra/jenkins-docker/README.md](../infra/jenkins-docker/README.md#mettre-à-jour-les-plugins)). `release.sh` n'a rien de propre aux plugins à modifier : la branche de `Jenkinsfile-Renovate` (`BASE_BRANCH`, repris dans le mail de redémarrage) et de `renovate.json` est déjà mise à jour à l'étape 4.
