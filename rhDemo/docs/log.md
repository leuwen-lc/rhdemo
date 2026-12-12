---
statut: journal
verifie_le: 2026-10-22
sources:
  - rhDemo/docs/index.md
---

# Journal de la documentation

Journal chronologique en ajout seul : ingestions, contrôles (lint) et réorganisations de la documentation. Les entrées les plus récentes sont **en bas**. Chaque entrée commence par `## [date] opération | titre`, ce qui permet de les lister avec `grep "^## \[" rhDemo/docs/log.md`.

Opérations : `ingest` (nouveau document ou mise à jour après un changement du code), `lint` (contrôle de cohérence), `restructure` (classement, renommage), `query` (réponse conservée comme page).

---

## [2026-10-22] lint | liens cassés vers des documents renommés

Six liens de `CLAUDE.md` pointaient vers des fichiers inexistants (`NETWORK_SECURITY_POLICY`, `CERTIFICATS-WEB`, `TESTS_SECURITY_COVERAGE`, `REGISTRY_SETUP`, `LOKI_STACK_INTEGRATION`, `GRAFANA_DASHBOARD`). Les mêmes noms étaient cités dans `README.md`, `Jenkinsfile-CI`, `Jenkinsfile-CD`, `values.yaml`, `networkpolicy-keycloak.yaml` et le README des tests Spring Security : corrigés (commit `5046868`).

Reste non traité : `OBSERVABILITY_STACK_INTEGRATION.md` renvoie trois fois vers `../infra/stagingkub/GRAFANA_DASHBOARD.md`, qui n'existe pas.

## [2026-10-22] lint | dérive du README stagingkub

`infra/stagingkub/README.md` corrigé : PostgreSQL 18.4 (au lieu de 16), Keycloak 26.7.2, Cilium 1.20.2, Helm 4.x, `ProxySettingsPolicy` et `RateLimitPolicy` (au lieu de `SnippetsFilter`), étapes réelles de `Jenkinsfile-CD`. `values.yaml` : références NGF 2.4.0 corrigées en 2.6.0 (commit `293dad4`).

## [2026-10-22] restructure | statuts et sources

Frontmatter (`statut`, `verifie_le`, `sources`) ajouté aux 43 documents de `rhDemo/docs/` (commit `7b90bed`) : 24 actifs, 13 historiques, 3 propositions, 3 journaux. Sans frontmatter : `fixcve-audit.md` (généré) et `SECURITY_ADVISORIES.md` (modifié par `fixcve-auto`).

Reclassements décidés : `STAGINGKUB_REBUILD_PIPELINE` et `NGINX_GATEWAY_FABRIC_MIGRATION` en historique ; `FIXCVE_AUTO_TODO` en historique avec un bilan des éléments non appliqués (F, G, H, J, tests en CI) ; `FIXCVE_AUTO_INCIDENTS` en journal ; `ALLOY_MIGRATION` : statut corrigé, la migration est réalisée.

Anomalie signalée, non corrigée : `TESTS_REFONTE.md` affirme qu'un socle Vitest a été introduit, mais `frontend/package.json` ne contient ni Vitest ni test unitaire.

## [2026-10-22] ingest | création de l'index et du journal

Création de [index.md](index.md) (catalogue des 45 documents de `rhDemo/docs/` et des README dispersés dans le dépôt, par catégorie) et de ce journal.

## [2026-10-22] lint | premier passage de docs-lint

Création du contrôle `rhDemo/scripts/docs-lint.py` (lecture seule, tests dans `scripts/tests/test_docs_lint.py`) et du skill `/docs-lint`. Premier passage : frontmatter, index et journal conformes ; liens et références à corriger, **non corrigés à ce stade** :

- `OBSERVABILITY_STACK_INTEGRATION.md` : 3 liens vers `../infra/stagingkub/GRAFANA_DASHBOARD.md` (inexistant).
- `OWASP_DEPENDENCY_CHECK.md` : liens vers `OWASP_JENKINS_PLUGIN.md`, `SECURITY_LEAST_PRIVILEGE.md`, `../renovate.json` (le fichier est à la racine du dépôt), `../Jenkinsfile` (devenu `Jenkinsfile-CI`).
- `SOPS_SETUP.md` : liens vers `../Jenkinsfile`, `SECURITY_LEAST_PRIVILEGE.md`, `REFACTOR_SECRETS_NAMING.md`, `ENVIRONMENTS.md` (désormais `../infra/ENVIRONMENTS.md`).
- `RENOVATE_AUTOMERGE_CI.md` : lien vers `../../.forgejo/workflows/README.md` (inexistant).
- `PAKETO-DOCKERFILE-MIGRATION.md` (historique, laissé tel quel) : liens vers `../Jenkinsfile`, `CHANGELOG-JENKINS-STAGINGKUB.md`, `JENKINS-NETWORK-ANALYSIS.md` (qui se trouve dans `docs/`).

## [2026-10-22] lint | correction des liens morts

Liens rétablis : `../Jenkinsfile` vers `../Jenkinsfile-CI` (`OWASP_DEPENDENCY_CHECK`, `SOPS_SETUP`, `PAKETO-DOCKERFILE-MIGRATION`, l'ancre de numéros de ligne étant retirée car périmée), `../renovate.json` vers `../../renovate.json`, `ENVIRONMENTS.md` vers `../infra/ENVIRONMENTS.md`, `JENKINS-NETWORK-ANALYSIS.md` vers le dossier `docs/`.

Liens retirés faute d'équivalent : `GRAFANA_DASHBOARD.md` (3 renvois dans `OBSERVABILITY_STACK_INTEGRATION`), `OWASP_JENKINS_PLUGIN.md`, `SECURITY_LEAST_PRIVILEGE.md` (`OWASP_DEPENDENCY_CHECK`, `SOPS_SETUP`), `REFACTOR_SECRETS_NAMING.md`, `CHANGELOG-JENKINS-STAGINGKUB.md`. Dans `RENOVATE_AUTOMERGE_CI`, `.forgejo/workflows/README.md` est conservé comme simple mention « supprimé du dépôt ». Résultat de `docs-lint.py` : 0 erreur, 0 avertissement.

## [2026-10-22] lint | reformulation de la mention de Vitest

`TESTS_REFONTE.md` affirmait qu'un socle Vitest avait été introduit alors que `frontend/package.json` n'en contient pas : reformulé en « pourrait être ajouté, si cela s'avère pertinent », avec renvoi vers l'étude `TESTS_FRONTEND_UNITAIRES.md` (qui reste une proposition).


## [2026-10-23] ingest | SECURITE_CA_EMUDHRA_PLAN

Nouveau document de suivi de l'analyse d'impact CVE-2026-111943 (CA intermédiaires eMudhra) : contexte, évaluation de l'exposition, résultats de la phase 0 (mesure des trust stores de 10 images et de l'hôte) et plan d'action en 3 phases. Ajouté à `index.md` (section Sécurité).

## [2026-10-23] ingest | correctif OpenJDK dans SECURITE_CA_EMUDHRA_PLAN

Ajout de la section « Correctif OpenJDK / Temurin » : le correctif Java est le build 25.0.5.0.2 (blocked.certs), absent de 25.0.5+8 et pas encore publié en image Temurin. Plan ajusté (contournement par vérification de révocation, test de contrôle).

## [2026-10-23] ingest | test de contrôle dans SECURITE_CA_EMUDHRA_PLAN

Ajout de la section 3 ter : résultats du test de contrôle (hôtes we-have-a-problem.com) sur 7 JDK et sur les magasins système (agent, nœud KinD, Alpine, hôte), avec et sans vérification de révocation.

## [2026-10-23] ingest | phase 1 dans SECURITE_CA_EMUDHRA_PLAN

États de la phase 1 mis à jour (nœud KinD corrigé, agent et contrôleur reconstruits, digests épinglés) et ajout de la mesure d'impact de la vérification de révocation (non viable globalement).

## [2026-10-23] ingest | acceptations fixcve-auto dans SECURITE_CA_EMUDHRA_PLAN

Ajout de la section 3 quinquies (CVE-2026-114406 et CVE-2026-91403 acceptées temporairement par fixcve-auto sur l'image Keycloak) et de l'action 1.9 (suivi du correctif Red Hat).

## [2026-10-23] lint | relecture de CERTIFICATS_WEB, REGISTRY, SECURITE_JENKINS_SERVICEACCOUNT_RBAC, TRIVY_SECURITY_SCAN

Avertissements de `docs-lint.py` (sources modifiées : `init-stagingkub.sh`, `.trivyignore.yaml`). `CERTIFICATS_WEB` et `SECURITE_JENKINS_SERVICEACCOUNT_RBAC` relus, contenu inchangé, `verifie_le` mis à jour. `REGISTRY` corrigé : le registry est celui de Jenkins (`registry:3`, TLS autosigné) et le nœud KinD est configuré en HTTPS par `hosts.toml` (et non par un mirror HTTP) ; ajout de l'étape de mise à jour de `ca-certificates` du nœud. `TRIVY_SECURITY_SCAN` : ajout d'une section sur `.trivyignore.yaml` (CVE acceptées temporairement), absente jusque-là.

## [2026-10-23] lint | durées des pipelines dans PIPELINES_CI_CD

Les durées « ~2 h max » (CI) et « ~30 min max » (CD) étaient les `timeout` des Jenkinsfile, pas les durées normales : remplacées par ~8 min (CI) et ~2 min (CD) hors contention, avec les timeouts indiqués à part. Même correction dans `CLAUDE.md`. Valeurs fournies par le mainteneur, non mesurées.

## [2026-10-29] lint | SECURITE_CA_EMUDHRA_PLAN : réécriture autour de l'état courant

Mesure : Temurin 25.0.5+8 (agent Jenkins reconstruit sur `inbound-agent:latest-jdk25`, contrôleur sur `jenkins:2.580.2-lts-jdk25`) retire les racines emSign G3, C3 et C1 de `cacerts` et rejette la chaîne eMudhra, alors que `blocked.certs` reste à 39 lignes ; les images Ubuntu et Alpine de `eclipse-temurin` et `maven` (25.0.4.1) ne sont pas encore corrigées. Le document est réécrit en tableau d'état par composant, actions réalisées / restantes, durcissement, process : suppression de l'historique des actions palliatives (contournement par vérification de révocation CRL, mesures intermédiaires par phase, alternative `blocked.certs`). `verifie_le` mis à jour. `index.md` inchangé.

## [2026-10-29] ingest | cache NVD de l'hôte dans FIXCVE_AUTO et OWASP_DEPENDENCY_CHECK

Le rescan Dependency-Check de fixcve-auto est resté bloqué 52 min (build #967) sur un cache NVD de l'hôte vieux de 20 jours. Ajout de la section « Cache NVD de l'hôte » à `FIXCVE_AUTO.md` (amorçage depuis le volume Jenkins, suppression du rapport périmé, interruption d'un cycle, réamorçage manuel) et d'une ligne à `FIXCVE_AUTO_INCIDENTS.md`. `OWASP_DEPENDENCY_CHECK.md` : section « Cache local » corrigée (emplacement réel `~/.m2/dependency-check-data` et volume `rhdemo-maven-repository`, les chemins `target/` et `/var/jenkins_home` étaient faux), durées de rattrapage mesurées, usage par fixcve. Les descriptions valent une fois la modification de `verify.py` approuvée (`fixcve-install.sh --trust`). `index.md` inchangé.

## [2026-10-29] restructure | DECISIONS.md et allègement de CLAUDE.md

Création de `DECISIONS.md` : les sections « Pourquoi… ? » de `CLAUDE.md` y sont déplacées, avec ajout de la décision sur le merge Renovate piloté par Jenkins. `CLAUDE.md` réécrit de 526 lignes à environ 110 : suppression des sections redondantes avec les docs (sécurité détaillée, pipelines, dépendances, composants Vue, liste de liens), ajout d'un tableau « si tu touches à X, lis Y », des commandes essentielles et d'une règle « une information volatile = un seul fichier source ». Corrige au passage la mention erronée « Dockerfile OpenJDK 21 ». `index.md` : ligne ajoutée.

## [2026-10-29] ingest | écosystème javascript (RetireJS) dans fixcve-auto

Le rollback du build #972 venait d'un trou du détecteur : les findings RetireJS (`pkg:javascript/`, ici DOMPurify 3.4.13 dans swagger-ui) étaient ignorés en silence, le stage OWASP paraissait propre et le correctif valide du build #970 était annulé. Ajout de l'écosystème `javascript` (détection, schéma, suppression par `packageUrl`, bloqué si CVSS ≥ 9 sans correctif, pas de revérification automatique) et d'un garde-fou de validation (stage en échec identique au stage d'origine sans détection : correctif conservé tant que ses findings ne sont pas cités dans l'échec). Suppression temporaire de CVE-2026-116803 et CVE-2026-116804 (aucun swagger-ui publié avec DOMPurify ≥ 3.4.17). `FIXCVE_AUTO.md` et `FIXCVE_AUTO_INCIDENTS.md` mis à jour, `index.md` inchangé. Les modifications de `fixcve-auto-poll.sh` et `fixcve-detect.py` valent une fois approuvées (`fixcve-install.sh --trust`).

## [2026-10-29] ingest | rollback fixcve-auto : suppressions préservées et revert en conflit abandonné

Le build #975 a fait annuler à tort l'acceptation de risque du #974 (CVE DOMPurify nouvelle, sans lien), puis le `git revert` est entré en conflit avec un commit voisin et a laissé le clone isolé en revert inachevé : fixcve-auto est resté bloqué 9 cycles. Deux garde-fous : un correctif réduit à des suppressions/documentation n'est plus annulé pour une CVE nouvelle (verdict `next_stage`, le build est rejoué comme une nouvelle panne), et un revert en conflit est abandonné (`rollback_conflict`, correctif conservé, attente humaine). `FIXCVE_AUTO.md` et `FIXCVE_AUTO_INCIDENTS.md` mis à jour, `index.md` inchangé. À approuver avec `fixcve-install.sh --trust` (modification de `fixcve-auto-poll.sh`).

## [2026-10-29] ingest | webhook SonarQube bloqué et healthcheck sans wget

Timeout de l'étape Quality Gate (builds #978+) : SonarQube 26.10 refuse les webhooks vers une adresse privée (`jenkins:8080`), `waitForQualityGate` n'est jamais notifié. Ajout de `SONAR_VALIDATEWEBHOOKS=false` au service `sonarqube`. Healthcheck réécrit avec `curl` (l'image n'a plus `wget`, conteneur `unhealthy` en continu). `infra/jenkins-docker/README.md` : section SonarQube complétée. `index.md` inchangé.

## [2026-11-05] ingest | fixcve-auto : alerte sur les correctifs de distribution des suppressions Trivy

La suppression temporaire de CVE-2026-111497 (brotli-libs, image nginx éphémère) n'était jamais revérifiée : les entrées Trivy `[PENDING_UPSTREAM_FIX]` étaient seulement listées dans `poll.log`. fixcve lit désormais l'avis OSV de distribution (`<DISTRO>-<CVE>`, sans dépendre du nom de sous-paquet) pour les entrées portant le jeton `[OSV:…]` et écrit une ligne `ALERTE` si un correctif est publié dans la branche installée (constaté : brotli 1.2.1-r0 dans Alpine v3.24). Pas de montée automatique. `FIXCVE_AUTO.md` mis à jour, `index.md` inchangé. À approuver avec `fixcve-install.sh --trust` (modification de `fixcve_lib/osv.py` et `resolve.py`).

## [2026-11-05] ingest | revue des exceptions Trivy : montées Keycloak 26.8.1 et nginx alpine-slim

Revue des 8 exceptions de `.trivyignore.yaml` par scan Trivy (base du jour) des images actuelles et candidates. Keycloak 26.7.2 → 26.8.1 corrige netty-handler (CVE-2026-75595), bcprov (CVE-2026-8763), freemarker (CVE-2026-84939) et ca-certificates (CVE-2026-114406). nginx 1.31.3-alpine → 1.31.8-alpine-slim : aucun tag `alpine` ne corrige brotli-libs (CVE-2026-111497), la variante slim ne l'embarque pas (config éphémère limitée aux modules du cœur). libexpat (CVE-2026-32767) absent de l'image nginx actuelle : exception obsolète. Restent : gosu (permanente, non corrigée dans postgres 18.6) et java-21-openjdk (CVE-2026-91403, sans correctif dans Keycloak 26.8.1). `SECURITE_CA_EMUDHRA_PLAN.md`, `TRIVY_SECURITY_SCAN.md` et `infra/stagingkub/README.md` mis à jour, `index.md` inchangé. `SECURITY_ADVISORIES.md` : section de revue en tête et résolution notée dans les sections concernées (édition manuelle demandée).

## [2026-11-05] ingest | eMudhra : image de l'application sur Temurin 25.0.5

`rhDemo/Dockerfile` : base d'exécution montée de `eclipse-temurin:25.0.3_9-jre-noble` (non épinglée) à `25.0.5_8-jre-noble`, épinglée par digest. Racines emSign G3, C3 et C1 absentes de `cacerts`, `ca-certificates` 20260816 ; test de contrôle (section 3 ter) : chaîne G3 rejetée par le nouveau JRE, acceptée par l'ancien. Le builder `maven:3.9-eclipse-temurin-25-noble` reste en 25.0.4.1 avec G3 (aucune image Maven corrigée). `SECURITE_CA_EMUDHRA_PLAN.md` mis à jour, `index.md` inchangé.

## [2026-11-05] ingest | contrôle de fraîcheur de la base Trivy en CI

Le téléchargement de la base Trivy dans `Jenkinsfile-CI` est masqué par `|| true`, et les scans tournent en `--skip-db-update` : un échec de téléchargement laissait scanner sur une base périmée sans alerte. Ajout d'un contrôle après le téléchargement : échec du stage si la base `vuln` a plus de 72 h (`UpdatedAt`) ou si la Java DB a dépassé sa date `NextUpdate`. Vérifié le 2026-11-05 : la base réellement utilisée (volume `rhdemo-trivy-cache`) était à jour ; la base de janvier 2026 trouvée dans `/var/jenkins_home/.cache/trivy` n'est utilisée par aucun build. `TRIVY_SECURITY_SCAN.md` mis à jour, `index.md` inchangé.

## [2026-11-05] ingest | Renovate : quarantaine des images Docker par Jenkins

Diagnostic : aucune PR de tag d'image tierce depuis fin juillet. Renovate ne trouve aucune date de publication pour les images (Docker Hub : 403 « pagination offset too large for anonymous requests » au-delà de 1 000 tags ; Quay et ghcr : pas de date) et `minimumReleaseAgeBehaviour=timestamp-required` les laisse indéfiniment en « Pending Status Checks » (dry-run debug, même résultat avec Renovate 43.249.5 et 43.288.0). Correction en conservant le délai : `minimumReleaseAge: null` et trailer `Quarantaine-Image: oui` pour la source docker dans `renovate.json` ; `Jenkinsfile-Renovate` applique la quarantaine (durée = `minimumReleaseAge` global lu sur `master`, comptée depuis la date serveur du premier commentaire du bot CI). Builder `maven:3.9-eclipse-temurin-25-noble` épinglé par digest. `RENOVATE_AUTOMERGE_CI.md` et `SECURITE_CA_EMUDHRA_PLAN.md` mis à jour, `index.md` inchangé.

## [2026-11-05] ingest | stagingkub : déploiement Keycloak 26.8.1 bloqué par un split-brain

Montée de Keycloak 26.7.2 → 26.8.1 bloquée (release Helm 98 en `pending-upgrade`). Le Deployment, en `RollingUpdate` (surge 1, indisponibilité 0), fait coexister l'ancien et le nouveau pod sur la même base. La découverte `JDBC_PING` les met en relation, mais `keycloak-netpol` bloque JGroups (7800, 57800) : le nouveau pod se déclare en split-brain, partition perdante, et depuis la 26.8 sa readiness reste DOWN. L'ancien pod n'est donc jamais supprimé. Correctif du chart : `keycloak.strategy: Recreate` (deux versions ne tournent plus sur le même schéma) et `keycloak.cache: local` (instance unique, plus de clustering), sans ouvrir de nouveaux flux réseau. Section de dépannage ajoutée dans `infra/stagingkub/README.md`, `index.md` inchangé.

## [2026-11-05] ingest | stagingkub : passage de Keycloak en Recreate refusé par le server-side apply

Le CD suivant (révision Helm 99) échoue avec `spec.strategy.rollingUpdate: Forbidden`. Helm 4 applique en server-side apply et ne peut pas supprimer `rollingUpdate`, une valeur par défaut sans propriétaire ; `rollingUpdate: null` est refusé de la même façon (dry-run serveur). Correction faite une seule fois sur le cluster : patch JSON de `spec.strategy` en `{type: Recreate}`, puis dry-run du manifeste Helm accepté. Procédure ajoutée dans la section de dépannage de `infra/stagingkub/README.md`, `index.md` inchangé.

## [2026-11-05] ingest | stagingkub : stratégies de mise à jour déclarées explicitement

`rhdemo-app` (`strategy` RollingUpdate, `maxSurge: 1`, `maxUnavailable: 0`) et les StatefulSets `postgresql-rhdemo` et `postgresql-keycloak` (`updateStrategy` RollingUpdate, `partition: 0`) déclarent désormais leur stratégie dans le chart, paramétrée dans `values.yaml`. Helm devient propriétaire de ces champs : un futur changement de stratégie s'appliquera sans le patch manuel nécessaire pour Keycloak. Dry-run serveur en server-side apply (gestionnaire `helm`) : manifestes acceptés et Helm propriétaire de `type` et `rollingUpdate`. Aucun redémarrage de pod, le template des pods ne change pas. `index.md` inchangé.

## [2026-11-05] ingest | Renovate : login du bot CI déclaré en constante

Le premier passage du pipeline avec la quarantaine des images échoue : « Identité du bot CI introuvable (GET /user) ». `GET /user` exige le scope `read:user`, absent de `ci-bot-forgejo-token` (scopes `repository` + `issue`). Plutôt que d'élargir le token, `Jenkinsfile-Renovate` déclare `CI_BOT_LOGIN = 'rhdemo-ci-bot'` dans son bloc `environment`. `RENOVATE_AUTOMERGE_CI.md` mis à jour, `index.md` inchangé.

## [2026-11-05] ingest | périmètre Trivy : applicatif en CI, composants système avant merge Renovate

`Jenkinsfile-CI` scannait `NGF_IMAGE` (2.6.7) alors que le chart installé sur stagingkub (`NGF_VERSION`, 2.6.0) déploie une autre image, et ne scannait aucun autre composant système. `NGF_IMAGE` est supprimé ; la CI scanne en plus les images de `global.images` du chart `rhdemo` lues dans `values.yaml` (busybox et postgres-exporter n'étaient pas scannés). Dans `Jenkinsfile-Renovate`, le chemin « composant d'infra » scanne avec Trivy les images rendues par le chart (`record_chart_images` dans `rbac-preflight-check.sh`, activée par `CHART_IMAGES_FILE`), fail-closed. Listes d'images de fixcve alignées (`TRIVY_IMAGES`, `fixcve-validate-json.py`, `registry.py`). Nouvelle entrée dans `DECISIONS.md` ; `TRIVY_SECURITY_SCAN.md`, `RENOVATE_AUTOMERGE_CI.md` et `IMAGE_VERSIONS_MANAGEMENT.md` mis à jour, `index.md` inchangé.

## [2026-11-05] ingest | Jenkins : un seul agent à la fois

`instanceCapStr` du template Docker Cloud `builder` passé de 2 à 1 dans `jenkins-casc.yaml` : tous les jobs sont sérialisés. Motif : le job Renovate s'allonge avec le scan Trivy des images des composants système, et la CI (polling `H/5`) pouvait démarrer au milieu de ses merges ; CD et Stagingkub-Upgrade-Deploy pouvaient aussi agir en même temps sur stagingkub. Pas de blocage mutuel : les déclenchements entre jobs sont en `wait: false`. `infra/jenkins-docker/README.md` mis à jour ; `JENKINS_AGENTS_EPHEMERES.md` (historique) et `CICD_JENKINS_VS_FORGEJO_ACTIONS.md` (proposition) laissés en l'état. `index.md` inchangé.

## [2026-11-06] ingest | Renovate : délai des images Docker par Docker Hub authentifié

La quarantaine Jenkins du 2026-11-05 ne se terminait jamais : le login du bot déclaré en constante (`rhdemo-ci-bot`) ne correspond pas à l'auteur réel des commentaires (`cibot-leuwen-lc`), si bien que chaque passage repartait de zéro (PR #352, trois commentaires « première observation » portant la même clé). Plutôt que de la corriger, elle est remplacée. Un dry-run Renovate (Replay Jenkins, `RENOVATE_DRY_RUN=lookup`) montre qu'avec un jeton Docker Hub en Bearer (`/v2/auth/token` ; Basic ignoré) Renovate obtient les dates des grosses images (maven, renovate, sonarqube), mais n'en associe aucune aux mises à jour de digest, qu'il ne retarde jamais. Mise en œuvre : `minimumReleaseAge` natif pour les versions (règle docker `minimumReleaseAge: null` et trailer supprimés de `renovate.json`, credential `dockerhub-renovate-readonly`) ; contrôle sans état dans `Jenkinsfile-Renovate` : digest actuel du tag sur Docker Hub et publié depuis 48 h. Images de Quay et ghcr basculées sur Docker Hub, à digest identique : `keycloak/keycloak`, `prometheuscommunity/postgres-exporter`, `zaproxy/zap-stable:2.17.0` ; chart NGF suivi par les releases GitHub. Tags flottants remplacés par des tags versionnés de même digest : `maven:3.9.16-eclipse-temurin-25-noble`, `docker-socket-proxy:v0.5.0` (`inbound-agent:latest-jdk25` conservé). fixcve (`registry.py`, tests) aligné. Nouvelle entrée dans `DECISIONS.md` ; `RENOVATE_AUTOMERGE_CI.md`, `IMAGE_VERSIONS_MANAGEMENT.md`, `OBSERVABILITY_STACK_INTEGRATION.md`, `SECURITE_CA_EMUDHRA_PLAN.md` et le README du chart mis à jour, `index.md` inchangé.

## [2026-11-06] lint | images, observabilité et Renovate réalignés sur les sources

`IMAGE_VERSIONS_MANAGEMENT.md`, `OBSERVABILITY_STACK_INTEGRATION.md` et `RENOVATE_AUTOMERGE_CI.md` réécrits et vérifiés le 2026-11-06. Images : inventaire réel (Dockerfile, usine logicielle, `kindest/node`, images épinglées par tag seul), procédure manuelle sur le digest de l'index et non plus celui d'une plateforme, plus de versions recopiées. Observabilité : document de 1 985 lignes ramené à l'architecture et au mode opératoire, sans blocs YAML recopiés ; points ouverts relevés (rétention Loki sans `retention_enabled` à vérifier, datasource Prometheus déclarée deux fois, `grafana-gateway.yaml` inutilisé, Alertmanager sans destinataire, métriques Keycloak non collectées). Renovate : bot CI `cibot-leuwen-lc` (le compte `rhdemo-ci-bot` cité partout n'existe pas), déclenchement quotidien, branche d'évolution non recopiée, OSS Index non exposé au build, `RHDemo-CI` qui reconstruit après merge ; correction de l'aiguillage : une PR d'image qui touche aussi un fichier Compose ou un Dockerfile est validée sans scan (chemin 4), et non par Maven. Nom du bot et credential `dockerhub-renovate-readonly` alignés dans `jenkins-casc.yaml`, le README et le QUICKSTART de Jenkins, `FIXCVE_AUTO.md` et un commentaire de `Jenkinsfile-Renovate`. `index.md` inchangé.

## [2026-11-06] ingest | Renovate : statut de délai vérifié avant merge, CRDs NGF produites par Renovate

Premier passage du nouveau pipeline (build #159) : délai et Docker Hub conformes, mais deux échecs. #354 (maven 3.10), ouverte le 05/11 sous l'ancienne règle, n'a jamais eu le délai de 7 jours : Jenkins l'aurait mergée à 55 h sans un conflit. `Jenkinsfile-Renovate` exige désormais le statut `renovate/stability-days` = `success` sur le dernier commit de Renovate, sauf pour une PR de digest seul (statut toujours `pending`, couverte par les 48 h). #358 (NGF 2.8.0) échouait faute de CRDs vendorées : `postUpgradeTasks` de `renovate.json` lance `vendor-gateway-api-crds.sh`, réécrit sans `kubectl` (asset `standard-install.yaml` de Gateway API, mêmes objets que `kubectl kustomize`, vérifié pour NGF 2.6.0 et 2.8.0), seule commande autorisée par `RENOVATE_ALLOWED_COMMANDS`. Entrée précédente : opération corrigée en `lint`. `RENOVATE_AUTOMERGE_CI.md`, `IMAGE_VERSIONS_MANAGEMENT.md` et le README de stagingkub mis à jour, `index.md` inchangé.

## [2026-11-06] ingest | RBAC de jenkins-infra-upgrader pour NGF 2.8.0

Build #160 : le vendoring des CRDs par `postUpgradeTasks` fonctionne, mais le dry-run de #358 échoue sur le RBAC. Cinq nouvelles CRDs (`tcproutes`, `udproutes` de Gateway API v1.6, `accesspolicies`, `externalloadbalancers`, `payloadprocessors` de NGF) ajoutées à la liste `update`/`patch` ; bloc miroir du `ClusterRole` `ngf-nginx-gateway-fabric` ajouté, ce garde-fou anti-élévation ne s'étant jamais déclenché pour NGF avant que le chart modifie ce `ClusterRole`. Liste établie par un dry-run serveur sous l'identité du compte, puis vérifiée règle par règle contre `helm template` du chart 2.8.0. `rbac/README.md` de stagingkub mis à jour, `index.md` inchangé.

## [2026-11-06] ingest | étude de migration Vue CLI vers Vite

Nouveau document `MIGRATION_VITE.md` (statut `proposition`) : le build Maven n'est touché que par la suppression de `BROWSERSLIST_IGNORE_OLD_DATA`, les contrats `npm run build` et `frontend/dist` restant identiques. Travaux : `vite.config.js`, `index.html` déplacé à la racine de `frontend/`, scripts npm. Points de vigilance : sortie dans `assets/` (mappages de `WebMvcConfig`), CSP, flux OAuth2 en dev. Gain principal : disparition de la chaîne webpack et de ses CVE devDependencies. `index.md` mis à jour.

## [2026-11-06] ingest | migration Vue CLI vers Vite réalisée

Frontend migré vers Vite 8 : `vite.config.js` (port 8081, proxy `/api`), `index.html` déplacé à la racine de `frontend/`, scripts npm `serve`/`dev`/`build`, `@vue/cli-service` et `source-map-js` retirés. Contrats Maven inchangés (`npm run build`, `frontend/dist`) ; `BROWSERSLIST_IGNORE_OLD_DATA` supprimé du POM. Assets désormais dans `assets/`. `owasp-suppressions.xml` allégé des entrées de la chaîne webpack. `MIGRATION_VITE.md` reclassé en `historique` avec son bilan, `INVENTAIRE_COMPOSANTS_OPEN_SOURCE.md` réaligné, `index.md` mis à jour.

## [2026-11-06] ingest | clôture des avis npm liés à la chaîne webpack

`owasp-suppressions.xml` ramené à 3 entrées (DOMPurify, 2 Spring Security) : la suppression `picomatch` est aussi retirée (4.0.7 via Vite, la 2.3.2 visée n'est plus installée). Mention « Résolu le 2026-11-06 » ajoutée à 9 avis de `SECURITY_ADVISORIES.md` (#1003, #974, #914, #907, #884, #849, #717, postcss 7.0.39, #936), à la demande de l'utilisateur malgré la règle de ne pas éditer ce fichier à la main. Non vérifié par un scan Dependency-Check local (clé NVD absente) : la preuve sera le prochain build CI.

## [2026-11-06] ingest | upgrade NGF 2.8.0 : RBAC et NetworkPolicy du hook cert-generator

Premier upgrade de NGF sous `default-deny-all` et sous le compte `jenkins-infra-upgrader`. Trois manques, tous liés au hook Helm `cert-generator` (devenu `pre-install, pre-upgrade` pour tous ses objets en 2.8.0) : (1) droits RBAC `delete`/`create` sur Role, RoleBinding et Job, `get` sur la GatewayClass `nginx` pour le rollback automatique, droits sur NginxGateway/NginxProxy ; (2) CiliumNetworkPolicy `allow-apiserver-cert-generator` (les pods du Job n'ont pas le label ciblé par `allow-apiserver-access`) ; (3) verbe `bind` restreint à ce Role, car le préflight RBAC échouait en `NotFound` quand le Role du hook n'existe pas entre deux upgrades. `SECURITE_NETWORK_POLICY.md` complété.

## [2026-11-06] ingest | observabilité : clôture des 4 points ouverts

Loki : `compactor.retention_enabled: true` ajouté (la rétention de 7 jours n'était jamais appliquée). Datasource Prometheus : source unique dans les values Grafana, ConfigMap du script remplacée par sa suppression. `grafana-gateway.yaml` supprimé, références corrigées. Alertmanager sans destinataire documenté comme choix assumé (pas d'egress). Section « Points ouverts » retirée de `OBSERVABILITY_STACK_INTEGRATION.md`. À appliquer sur le cluster : relancer les scripts Loki et Grafana puis contrôler `kubectl get cm -n loki-stack loki -o yaml | grep -A3 compactor`.

## [2026-11-16] ingest | étude de renouvellement rapide des secrets

`ETUDE_ROTATION_SECRETS.md` (proposition) : inventaire de 18 secrets dont la fuite permet écriture, facturation ou malveillance (clé AGE, Cosign, tokens Codeberg, kubeconfigs, `admin` Jenkins, SMTP, Claude, secrets applicatifs…), capacités d'API de chaque fournisseur, script d'orchestration `rotate-secrets.sh` proposé avec un mode urgence ordonné, plan en 5 phases. Constats annexes : `adminPassword: "admin123"` dans `grafana-values.yaml` local, défaut `sonar123`, `.env` Jenkins en clair, tokens Kubernetes sans expiration.

## [2026-11-16] ingest | étude de rotation des secrets : décisions de l'utilisateur

`ETUDE_ROTATION_SECRETS.md` complété avec les réponses aux 4 questions ouvertes : abonnement Claude (rotation manuelle), 2FA absente sur les bots Codeberg (activation ajoutée en phase 0, mots de passe des bots inventoriés en #6b), SMTP par l'API Infomaniak, compte personnel hors script. API Infomaniak vérifiée dans la spécification OpenAPI officielle : rotation possible via les accès appareil de la boîte (scope `mail`), pas de champ mot de passe sur la route `mail_hostings` d'une boîte ; non testé sur le compte.

## [2026-11-16] ingest | corrections immédiates hors étude de rotation

`install-or-upgrade-grafana.sh` refuse un mot de passe admin de moins de 16 caractères. `infra/jenkins-docker/docker-compose.yml` n'a plus de défaut `sonar123` pour `SONAR_DB_PASSWORD` (syntaxe `${VAR:?}`, démarrage refusé sans la variable). Fichiers `.env` de jenkins-docker et dev passés en 600 par l'utilisateur. Constats du §1.3 de `ETUDE_ROTATION_SECRETS.md` annotés.

## [2026-11-16] ingest | défaut ZAP_API_KEY supprimé, pas de SOPS pour les fichiers locaux

`docker-compose.zap.yml` : plus de défaut `changeme` pour `ZAP_API_KEY` (la CI génère une clé aléatoire par build) ; démarrage manuel et arrêt adaptés dans `infra/jenkins-docker/README.md`. `ETUDE_ROTATION_SECRETS.md` : décision de ne pas chiffrer par SOPS les fichiers locaux non versionnés (clé AGE lisible par le même compte), recommandation retirée du §4.2 et de la phase 3 ; inventaire des fichiers locaux à secrets (tous en 600) ; phase 0 marquée réalisée sauf deux points non confirmés.

## [2026-11-16] ingest | ZAP : port non publié, API restreinte ; étude allégée

`docker-compose.zap.yml` : publication du port 8090 sur l'hôte supprimée (proxy ouvert sur le LAN pendant chaque build, la CI passe par le réseau Docker) ; `api.addrs` restreint à localhost (IPv4/IPv6), au nom `owasp-zap` et à 172.16.0.0/12. ZAP contrôle l'adresse du client et l'en-tête Host : testé avec un vrai conteneur ZAP (healthcheck et appel par `owasp-zap` acceptés, client 192.168.x et mauvaise clé refusés). `ETUDE_ROTATION_SECRETS.md` §1.3 : constats corrigés retirés à la demande de l'utilisateur, renvoi vers ce journal.

## [2026-11-16] ingest | ports Jenkins limités à la boucle locale ; priorité aux secrets exposés sur Internet

`infra/jenkins-docker/docker-compose.yml` : ports 8080 et 50000 (Jenkins), 9020 (SonarQube) et 5000 (registry sans authentification) publiés sur `127.0.0.1` au lieu de toutes les interfaces (joignables depuis le LAN, les règles iptables de Docker passant avant ufw). Agents, SonarQube, cosign et KinD passent par le réseau Docker ; le daemon de l'hôte pousse sur `localhost:5000`. Prise en compte au prochain `start-jenkins.sh`. `ETUDE_ROTATION_SECRETS.md` : colonne « Expo. » (Internet, LAN, Local) dans l'inventaire, token API Infomaniak ajouté (#19), ordre d'urgence du §3.3 refondu (secrets exploitables depuis Internet d'abord, exception en cas de compromission de Jenkins).

## [2026-11-17] ingest | anciens secrets Codeberg Actions vérifiés, 2FA du compte personnel

`ETUDE_ROTATION_SECRETS.md` : l'utilisateur a vérifié qu'il ne reste aucun secret Actions sur Codeberg (niveaux dépôt, organisation et utilisateur) ; les valeurs reprises dans Jenkins (`renovate-forgejo-token`, `renovate-gpg-key`, `renovate-github-token`) restent à renouveler selon l'étude. Constat retiré du §1.3, phase 0 terminée (2FA activée aussi sur le compte personnel, revue de ses tokens et clés SSH faite).

## [2026-11-17] ingest | renouvellement des secrets : phase 1 implémentée

`scripts/rotate-secrets.py` et `scripts/rotation_lib/` (Python, comme fixcve) : inventaire `secrets/inventory.yaml` sans valeur (20 entrées, numéros de l'étude), `--list`, `--check` (code retour 1 en cas de retard), `--preflight`, `--dry-run`, `--record`. Rotations automatisées : tokens des bots Codeberg (#3, #4, #5), clé GPG de Renovate avec preuve de possession (#7), accès appareil SMTP Infomaniak avec test de connexion SMTP (#12), valeur saisie puis propagée (#14). Le nouveau secret est vérifié avant d'être propagé, l'ancien révoqué seulement ensuite ; rollback si rien n'a été propagé. Tests `scripts/tests/test_rotation.py` avec faux serveurs locaux. `ETUDE_ROTATION_SECRETS.md` : §3 aligné sur l'implémentation (Python, ordre vérifier puis propager, dates de rotation dans le journal local et non dans l'inventaire), nouveau §3.4 (utilisation), piste des tokens restreints à un dépôt (Forgejo 17).

## [2026-11-17] ingest | renouvellement des secrets : premier essai réel

`fixcve-forgejo-token` renouvelé par `rotate-secrets.py` (nouveau token vérifié avec push sur le dépôt, ancien `fixcve-token` révoqué). Corrections du script pendant l'essai : décodage Latin-1 du XML Jenkins, masquage des valeurs recopiées par Forgejo dans ses erreurs 401 (une valeur saisie avait été affichée et journalisée, ligne purgée), vérification d'un token par le droit sur le dépôt et non par `GET /user` (portée `user` requise). Portées du token fixcve ramenées à `write:repository` dans l'inventaire.

## [2026-11-17] ingest | SMTP Infomaniak : rotation semi-manuelle

`ETUDE_ROTATION_SECRETS.md` §2, §3.4, §4.8, §6 : l'adresse des notifications est une boîte my kSuite ; les accès appareil de l'API (hébergements mail) ne s'y appliquent pas, et les mots de passe d'application n'ont pas de route de suppression, leur création exigeant un token `user_password` valable pour tout le compte. Rotation #12 semi-manuelle (création et suppression dans le Manager, test SMTP et mise à jour de Jenkins par le script), token API Infomaniak (#19) retiré de l'inventaire. Script : méthode `manual-value` avec `verify: smtp`, client Infomaniak supprimé (`rotation_lib/smtp.py`).

## [2026-11-17] ingest | SMTP Infomaniak : appareil dédié à Jenkins

Essai réel de `rotate-secrets.py smtp-infomaniak` : un mot de passe d'application du compte Infomaniak est refusé en SMTP (535), celui de juillet 2026 n'avait jamais servi (Jenkins utilisait le mot de passe principal de la boîte). Un « appareil » dédié (Gérer mon adresse mail > Appareils) fonctionne : Jenkins utilise désormais son mot de passe. `ETUDE_ROTATION_SECRETS.md` §1.1, §2, §3.4, §4.8, §6 et `secrets/inventory.yaml` corrigés (appareil au lieu de mot de passe d'application). Script : test SMTP prolongé à une minute, identifiant affiché, alerte sur les espaces dans la valeur collée.

## [2026-11-17] ingest | étude OpenBao

Nouveau `ETUDE_OPENBAO.md` (proposition) : apport d'OpenBao par secret de l'inventaire (faible pour les secrets exposés sur Internet, fort pour Cosign via Transit, PostgreSQL via rôles statiques, audit et retrait des secrets de Git), compatibilités vérifiées au 2026-11-17 (cosign `openbao://`, ESO via le fournisseur Vault ; plugin Jenkins et moteur kubernetes à vérifier), architecture dans `jenkins-docker`, déverrouillage Shamir via KeePassXC, plan en 6 étapes. `ETUDE_ROTATION_SECRETS.md` : phase 2 mise en attente de cette décision. Index mis à jour.

## [2026-11-17] ingest | portées du token Renovate

`RENOVATE_AUTOMERGE_CI.md`, `infra/jenkins-docker/QUICKSTART.md`, `infra/jenkins-docker/README.md`, commentaires de `jenkins-casc.yaml` et `Jenkinsfile-Renovate` : la « portée user » exigée par Renovate est `read:user` (avec `write:repository`, `write:issue`, `read:organization`), confirmé par le scan Renovate qui suit le renouvellement du token. Mentions des anciens secrets Codeberg Actions retirées, renvoi vers `rotate-secrets.py` et `secrets/inventory.yaml`.

## [2026-11-19] ingest | Java4Shell et clôture de l'incident eMudhra

CI en échec sur l'image Keycloak : le CRITICAL est CVE-2026-114938 (Java4Shell, JDK Red Hat 21.0.13, sans correctif, Keycloak 26.8.2 compris) et non CVE-2026-91403, déjà exclue. Contournement `-XX:-UseBASE64Intrinsics` posé sur Keycloak (trois environnements), l'application et Jenkins ; exclusion Trivy `[MITIGATED]`. CVE-2026-91403 passée en acceptation permanente (Red Hat `will_not_fix`). Builder `maven:3.10.0-eclipse-temurin-25-noble` et SonarQube 26.11 épinglés par digest (Temurin 25.0.5) ; ZAP et nginx constatés corrigés en amont. `SECURITE_CA_EMUDHRA_PLAN.md` réécrit en bilan et reclassé `historique` (`index.md` : déplacé dans « Traces de migration »). `TRIVY_SECURITY_SCAN.md` mis à jour ; `SECURITY_ADVISORIES.md` : entrée en tête (édition manuelle demandée).

## [2026-11-19] ingest | détection des exclusions Trivy obsolètes

Aucun contrôle n'existait : `fixcve-auto` ne revérifie que les entrées `[PENDING_UPSTREAM_FIX]`, et pour les paquets système uniquement sur Alpine, Debian et Ubuntu. `vars/rhDemoLib.groovy` : le scan JSON passe en `--show-suppressed` et `aggregateTrivyResults` liste les entrées de `.trivyignore.yaml` qui n'ont exclu aucun finding (avertissement non bloquant, `trivy-reports/trivyignore-obsolete.txt`). Constaté en testant : Trivy ignore `pkg-name`, une entrée exclut la CVE dans tous les paquets (l'exclusion « gosu » porte en réalité sur le paquet `stdlib`) ; comparaison faite par identifiant seul, en-tête de `.trivyignore.yaml` corrigé. `TRIVY_SECURITY_SCAN.md` mis à jour, `index.md` inchangé.

## [2026-11-19] ingest | SonarQube démarré seulement pendant la CI

Pour libérer la mémoire du poste (environ 1,3 Go au repos), SonarQube et sa base ne tournent plus en permanence. `vars/rhDemoLib.groovy` : `startSonarQube()` (`docker start`, attente de l'état `UP` jusqu'à 8 min, migration de base lancée par l'API après une montée de version) et `stopSonarQube()` (`docker stop`), toutes deux idempotentes. `Jenkinsfile-CI` : démarrage au début du stage d'analyse, arrêt dans le `post` de la Quality Gate et dans le `post` global. `start-jenkins.sh` crée les conteneurs sans les démarrer. Testé depuis l'image de l'agent : arrêt et démarrage, chacun deux fois de suite ; démarrage en 3 min 15. `infra/jenkins-docker/README.md`, `QUICKSTART.md` et `PIPELINES_CI_CD.md` mis à jour, `index.md` inchangé.

## [2026-11-19] ingest | attente « waiting for available executor » sans autre build

Cause trouvée dans les logs du contrôleur : l'arrêt d'un agent échoue (`Broken pipe`, connexion keep-alive fermée par `docker-socket-proxy` après 10 s d'inactivité, pas de nouvel essai du plugin Docker). Le conteneur orphelin occupe l'unique place (`instanceCap 1`) jusqu'au passage du `DockerContainerWatchdog`, toutes les 300 s par défaut ; constaté le 2026-11-19 : 3 min d'attente. Période du watchdog réduite à 30 s (propriété système dans le `JAVA_OPTS` du contrôleur). `infra/jenkins-docker/README.md` (dépannage) mis à jour, `index.md` inchangé.

## [2026-11-20] ingest | CHANGELOG.md extrait du README

Le changelog quitte `README.md` pour un `CHANGELOG.md` à la racine du dépôt (convention Keep a Changelog, versions de la plus récente à la plus ancienne). Les entrées 1.1.0 à 1.1.10 sont reprises sans réécriture ; la 1.1.10, publiée, perd sa mention « en cours ». Ajout de la section 1.1.11 (en cours), synthèse des commits depuis `1.1.10-RELEASE`. `README.md` renvoie vers le nouveau fichier, `GIT-PROCEDURE-RELEASE.md` (prérequis) et `index.md` mis à jour.

## [2026-11-20] ingest | relance de release.sh pre-merge après conflit avec master

Après résolution d'un conflit à l'étape 3 (merge de master), la relance de `release.sh pre-merge` échouait à l'étape 2 : `git pull --rebase` défaisait le commit de merge local et rejouait les commits de master, avec le même conflit. L'étape 2 passe en `git pull --rebase=merges`, qui conserve le merge (vérifié sur un clone : branche inchangée, sans conflit). `GIT-PROCEDURE-RELEASE.md` mis à jour (étape 3 et marche à suivre après conflit).

## [2026-11-20] restructure | FIXCVE_AUTO_TODO renommé en FIXCVE_AUTO_REFONTE

Le plan d'évolutions de fixcve-auto, essentiellement appliqué, est renommé `FIXCVE_AUTO_REFONTE.md` (le nom `TODO` ne correspondait plus à son statut historique). Contenu inchangé. Références mises à jour dans `index.md`, `FIXCVE_AUTO.md` et `CHANGELOG.md` ; les entrées antérieures de ce journal gardent l'ancien nom.

## [2026-11-20] ingest | ETUDE_OPENBAO : résultats du prototype (étape 0)

Prototype jetable (OpenBao 2.7.2, Jenkins et KinD jetables, supprimés ensuite) : cosign 3.1.4 des agents signe par Transit (`openbao://` et `hashivault://`, montage non standard), le plugin Jenkins HashiCorp Vault fonctionne avec OpenBao (AppRole, KV v2, `withCredentials` inchangé), le moteur kubernetes est intégré mais ses tokens ne sont pas révocables avant expiration, mémoire inférieure à 30 Mo. Points *à vérifier* levés, nouveau §7.1, décision de continuer. L'étude reste au statut `proposition`.

## [2026-11-20] ingest | ETUDE_OPENBAO : guide de reprise des étapes 1 à 5

Nouveau §7.2 pour reprendre l'étude sans le contexte du prototype. Il liste par étape les acquis vérifiés (configuration du serveur, initialisation, AppRole, symboles JCasC du plugin, politique Transit de cosign, moteur kubernetes) et les points non couverts : TLS et confiance du contrôleur Jenkins, token de signature cosign obtenu par le pipeline, double clé publique dans la CD, authentification Kubernetes et flux réseau d'ESO, accès d'OpenBao à PostgreSQL hors du cluster (point d'architecture, ajouté au §8), token durable du moteur kubernetes.

## [2026-11-20] ingest | Jenkins : montage du dossier JCasC au lieu du fichier

`jenkins-casc.yaml` déplacé dans `infra/jenkins-docker/casc/`, et `docker-compose.yml` monte désormais ce dossier (`./casc:/var/jenkins_home/casc_configs:ro`). Motif : le montage du fichier seul restait attaché à l'inode présent au démarrage ; après le `sed -i` de `release.sh post-merge`, le contrôleur voyait encore l'ancienne branche (`evolutions-post-1.1.10`) jusqu'au redémarrage. Une modification se prend maintenant en compte par « Reload existing configuration ». `Dockerfile.jenkins` (`COPY`, `CASC_JENKINS_CONFIG` sur le dossier), `release.sh` (chemin, rappel de rechargement en fin de post-merge), README et QUICKSTART de Jenkins, `GIT-PROCEDURE-RELEASE.md` (étape de rechargement) et chemins dans `INVENTAIRE_COMPOSANTS_OPEN_SOURCE.md`, `PIPELINES_CI_CD.md`, `RENOVATE_AUTOMERGE_CI.md`, `TESTS_MUTATION.md`, `ETUDE_ROTATION_SECRETS.md` mis à jour. `JENKINS_AGENTS_EPHEMERES.md` (historique) : seul le chemin du frontmatter `sources` est corrigé, corps inchangé. `index.md` inchangé.

## [2026-11-20] ingest | ETUDE_OPENBAO : credentials de fixcve-auto

L'étude omettait `~/.config/rhdemo-fixcve/credentials.sops.yaml` (tokens Jenkins et Codeberg, clé NVD), déchiffré par le cron de fixcve-auto avec la clé AGE : sans le migrer, la clé AGE ne peut pas être abandonnée. Ajouts : ligne dans les §1 et §2, identité AppRole `fixcve` au §4.2, impact au §6, nouvelle étape 1 bis (0,5 jour, lecture par `curl`, liaison du `secret_id` à l'adresse locale à vérifier) aux §7 et §7.2, précision au §9. Sources du frontmatter complétées par les scripts fixcve. L'étude reste au statut `proposition`.

## [2026-11-20] ingest | ETUDE_OPENBAO : déverrouillage par age -p

Le Secret Service de KeePassXC n'est pas utilisable sur le poste (service D-Bus déjà fourni par le trousseau GNOME, KeePassXC en snap). Mode recommandé du §5 remplacé : clé de déverrouillage chiffrée par `age -p` dans un fichier dédié, transmise à l'API `sys/unseal` par l'entrée standard. Nouveau §5.1 (alternatives comparées, règles : phrase de passe forte, usage et sauvegarde séparés, token root exclu, secours par saisie masquée). §7 et §7.2 alignés ; l'acquis `bao operator unseal <clé>` signale que la clé passée en argument est visible dans `ps`. L'étude reste au statut `proposition`.

## [2026-11-21] ingest | ETUDE_OPENBAO : déverrouillage manuel, rotation PostgreSQL sans moteur database

Déverrouillage retenu : clé gardée dans KeePassXC et collée à la main dans `bao operator unseal` lancé sans argument ; `age -p` devient une alternative écartée (§5.1). §5 complété : pas de déverrouillage automatique sans affaiblir la protection, et une mise à jour Renovate de l'image ne scelle pas OpenBao (conteneur recréé seulement au `docker compose up` manuel). PostgreSQL : moteur database abandonné pour ne pas exposer la base ; rotation à la demande par `rotate-secrets.py` (KV, synchronisation ESO forcée, `ALTER ROLE` par `kubectl exec`, `rollout restart`). Verdict, §2 (#15), §3, §4.2, §7, §7.2 (étape 4) et §8 alignés. L'étude reste au statut `proposition`.

## [2026-11-21] ingest | ETUDE_OPENBAO : autorité locale et certificats TLS

L'étude supposait une « autorité locale du registry » inexistante : tous les certificats sont auto-signés (registry pour 10 ans). Ajouts : ligne TLS au §1, ligne #18 détaillée au §2, nouveau §4.3 (autorité locale créée dès l'étape 1 avec racine hors ligne, certificat d'OpenBao émis hors d'OpenBao ; à l'étape 5, intermédiaire dans le moteur PKI, `shared-tls-cert` par cert-manager à durée courte, registry pour un an, ephemere inchangé ; distribution de l'autorité). §4.1, §7 (étape 5 portée à 2 jours, total 6,5 jours), §7.2 et §8 alignés. Sources du frontmatter complétées. L'étude reste au statut `proposition`.

## [2026-11-21] ingest | OPENBAO : étapes 1 à 4 codées (branche evolution_openbao)

Nouveau `OPENBAO.md` (actif) : architecture, installation dans l'ordre, déverrouillage, rotation, sauvegarde, retour arrière, points vérifiés sur un OpenBao et un Jenkins jetables et points à valider au premier déploiement (ESO, NetworkPolicy Cilium vers OpenBao, rotation PostgreSQL réelle). Code : conteneur OpenBao et autorité locale dans `infra/jenkins-docker/openbao/`, plugin Jenkins et truststore, `openbao-migrate.py`, cibles et méthodes OpenBao de `rotate-secrets.py`, signature Cosign par Transit dans la CI et double clé dans la CD, ESO dans stagingkub (la CD ne déchiffre plus `secrets-stagingkub.yml`), lecture des credentials de fixcve-auto par AppRole. Mis à jour : statut d'`ETUDE_OPENBAO.md`, `DECISIONS.md` (« Pourquoi OpenBao en plus de SOPS »), `PIPELINES_CI_CD.md`, `FIXCVE_AUTO.md`, invariant Secrets de `CLAUDE.md`, `index.md`.

## [2026-11-21] ingest | Ephemere : secrets générés à chaque build, plus de SOPS

`Jenkinsfile-CI` ne déchiffre plus `secrets-ephemere.yml` : le stage « Génération Secrets ephemere » tire des valeurs aléatoires (environnement jetable) et écrit le même fichier de variables. Le credential `sops-age-key` n'est plus utilisé par aucun pipeline. Mis à jour : `OPENBAO.md` (section Ephemere, retour arrière), `PIPELINES_CI_CD.md`, `QUICKSTART.md` de Jenkins, `secrets/README-SECRETS-SEPARATION.md`, `inventory.yaml` (#16), commentaire JCasC, invariant Secrets de `CLAUDE.md`. `secrets-ephemere.yml` reste dans le dépôt jusqu'à l'abandon de SOPS.

## [2026-11-21] ingest | OPENBAO : Name Constraints sur l'autorité locale

`init-local-ca.sh` ajoute des *Name Constraints* critiques à la racine et à l'intermédiaire (noms internes et plages privées seulement) : une clé d'autorité volée ne permet plus d'émettre un certificat accepté pour un nom externe. Vérifié avec OpenSSL, Java et Go (certificats internes acceptés, `codeberg.org`, nom imposteur et IP publique refusés). `OPENBAO.md` complété (architecture, installation, points vérifiés).

## [2026-11-21] ingest | OPENBAO : CI et CD vertes, rotation scriptée des secrets Keycloak

`RHDemo-CI` et `RHDemo-CD` vertes sur la branche : secrets d'ephemere générés, signature par la clé Transit, vérification par la CD, `ExternalSecret` prêts. La procédure manuelle `stagingkub-app-secrets` est remplacée par trois méthodes de `rotate-secrets.py` (`keycloak-client-secret`, `keycloak-admin`, `keycloak-users`), qui passent par l'API d'administration de Keycloak (`rotation_lib/keycloak.py`) ; l'ancienne procédure était inexacte (`init-keycloak` ne modifie pas un utilisateur existant, `KEYCLOAK_ADMIN_PASSWORD` ne sert qu'au premier démarrage). `rhDemoInitKeycloak` n'écrit plus le secret du client dans ses logs. `OPENBAO.md` et `inventory.yaml` mis à jour.

## [2026-11-21] restructure | OPENBAO : fin de la migration, abandon de SOPS

Branche `evolutions_openbao_postmigration`. Valeurs héritées de SOPS renouvelées (rotations PostgreSQL et Keycloak validées sur le vrai cluster), puis tout ce qui ne servait qu'à la migration est retiré :
- fichiers `secrets-ephemere.yml`, `secrets-stagingkub.yml` et `secrets-env.yml.template` supprimés ; SOPS retiré de `Dockerfile.agent`, de `rotation_lib` (cible `sops`), de `fixcve-auto-poll.sh` et de `fixcve-install.sh` ; entrée `sops-age-key` retirée de l'inventaire ;
- `openbao-migrate.py` devient `openbao-setup.py` : `stagingkub` génère les valeurs, `fixcve` demande le token Jenkins et émet le token Codeberg, nouvelle commande `fixcve-nvd` ; idempotent ;
- `Jenkinsfile-CD` ne vérifie plus qu'avec `cosign-public-key-transit` (plus d'image signée par l'ancienne clé à redéployer) ;
- `configure-openbao.sh generate-root` : jeton root ponctuel depuis la clé de déverrouillage, OTP jamais affiché ni passé en argument.

`OPENBAO.md` réécrit pour une installation à blanc. `SOPS_SETUP.md` et `ETUDE_OPENBAO.md` reclassés `historique`. Mis à jour : `DECISIONS.md`, `PIPELINES_CI_CD.md`, `FIXCVE_AUTO.md`, `PARAMETRAGE-APPLICATIF-AVEC-KUB.md`, `INVENTAIRE_COMPOSANTS_OPEN_SOURCE.md`, `OBSERVABILITY_STACK_INTEGRATION.md`, `RENOVATE_AUTOMERGE_CI.md`, README de `secrets/`, `jenkins-docker` (README, QUICKSTART), `stagingkub` (README, README-INIT-KEYCLOAK), `infra/dev/README.md`, `ENVIRONMENTS.md`.

## [2026-11-21] ingest | INSTALLATION_COMPLETE : ordre d'installation depuis une machine vide

Nouveau guide `INSTALLATION_COMPLETE.md` : séquence d'installation de toute la chaîne (dev, Jenkins et registry, OpenBao, CI et ephemere, stagingkub, CD et Keycloak, observabilité, Renovate, fixcve-auto, fin d'installation, routine après redémarrage), qui renvoie à la documentation de chaque composant. Il explicite deux dépendances d'ordre : l'autorité locale d'OpenBao avant le premier démarrage de Jenkins, et la réémission du certificat d'OpenBao après la création du cluster KinD. La section « Utiliser le projet » du `README.md` racine y renvoie désormais ; note ajoutée dans le `QUICKSTART.md` de Jenkins.

## [2026-11-21] ingest | ROTATION_SECRETS : guide d'exploitation, étude de rotation mise à jour

Nouveau guide `ROTATION_SECRETS.md` : tâches récurrentes (déverrouillage, `--check` en cron, `secret_id` AppRole avant 100 jours, certificat d'OpenBao annuel, intermédiaire à 5 ans, GPG et token SonarQube), usage de `rotate-secrets.py`, ordre de rotation d'urgence, lecture d'une valeur dans OpenBao et tableau des identifiants (Keycloak, profils de l'application, Grafana, Jenkins, ephemere). Renvoie à `OPENBAO.md` pour le détail des rotations.

`ETUDE_ROTATION_SECRETS.md` mis à jour pour OpenBao (stockage, Cosign par Transit sans re-signature, stagingkub réalisé, AGE sans objet, nouveaux secrets #20 à #24) ; reste `proposition` : kubeconfigs à automatiser, mode `--emergency`, rappel par cron, tokens Codeberg restreints au dépôt. Kubeconfigs (#8, #9) passés de `planned` à une procédure manuelle dans l'inventaire.

## [2026-11-21] ingest | OPENBAO : mot de passe admin de Grafana dans OpenBao

Le mot de passe admin de Grafana passe du fichier local `grafana-values.yaml` (ignoré par Git, donc absent du checkout Jenkins : les pipelines Renovate et Upgrade-Deploy de Grafana ne pouvaient pas aboutir) à OpenBao (`kv/observability/grafana`). ESO le recopie dans le Secret `grafana-admin` de `loki-stack` (`external-secrets/observability.yaml`, rôle OpenBao `eso-observability` limité à `kv/observability/*`), lu par Grafana via `admin.existingSecret`. `grafana-values.yaml` devient versionné, le modèle disparaît. Nouvelle commande `openbao-setup.py observability`, rotation automatisée `rotate-secrets.py grafana-admin` (synchronisation, redémarrage, connexion de vérification, retour arrière). Mis à jour : `OPENBAO.md`, `ROTATION_SECRETS.md`, `OBSERVABILITY_STACK_INTEGRATION.md`, `INSTALLATION_COMPLETE.md`, `ETUDE_ROTATION_SECRETS.md`. Les mots de passe de `.env` (Jenkins, base SonarQube) restent hors d'OpenBao par choix (démarrage de Jenkins sans dépendre d'OpenBao).


## [2026-11-22] ingest | ETUDE_FIXCVE_DANS_JENKINS

Étude de faisabilité : fixcve-auto lancé par un job Jenkins (`RHDemo-FixCVE`) au lieu du cron du poste. Faisable sans réécrire la machine à états (le poller accepte déjà ses chemins en variables d'environnement). Points durs : racine de confiance (épinglage des scripts), état persistant avec des agents éphémères, déclenchement des phases A et B, file d'attente à un agent. Huit décisions à prendre (T1 à T8), avec recommandations. Constat annexe : token du push Renovate visible dans l'URL.

## [2026-11-22] ingest | ETUDE_FIXCVE_DANS_JENKINS : décisions

Décisions T1 à T8 consignées : épinglage des scripts abandonné (Jenkinsfile lu sur la branche, comme CI et Renovate), modèle d'agent dédié `fixcve` avec le volume `rhdemo-fixcve-state` et nuage plafonné à un conteneur, déclenchement en `post { always }` de la CI avec cron de secours, token du bot dans `kv/jenkins/`, rapports par `copyArtifacts`, branche de validation reportée, mode local retiré (essais dans Jenkins par `DRY_RUN`), notifications par mail. Correction : un second modèle d'agent n'isole pas l'état de la CI (socket Docker de l'hôte monté dans chaque agent) ; garde-fou ajouté sur l'auteur du commit reverti.

## [2026-11-22] ingest | FIXCVE_AUTO : exécution dans Jenkins

Mise en œuvre de `ETUDE_FIXCVE_DANS_JENKINS.md` : fixcve-auto quitte le cron du poste pour le job Jenkins `RHDemo-FixCVE` (`Jenkinsfile-FixCVE`, point d'entrée `scripts/fixcve-state.sh`), déclenché par le `post { always }` de `Jenkinsfile-CI` et par un cron de secours horaire. Agent dédié `fixcve` (volume d'état `rhdemo-fixcve-state`, cache Maven partagé, sans socket Docker), nuage Docker plafonné à un conteneur. Poller : credentials par variables d'environnement (`fixcve-forgejo-token`, `fixcve-jenkins-api` dans `kv/jenkins/`, `nvd-api-key`), checkout neuf, push avec rejeu sur origin, `DRY_RUN`, actions d'exploitation (`resume`, `clear-blocked`, `replay`, `status`), mails sur halte, rollback, blocage et `ALERTE` ; revert limité aux commits du bot. Retirés : clone isolé, épinglage des scripts, AppRole et policy `fixcve`, `kv/fixcve/*`, amorçage NVD, bac à sable local. T5 révisée : l'API REST de Jenkins reste nécessaire (stage en échec, console, commit construit). Mis à jour : `FIXCVE_AUTO.md`, `OPENBAO.md` (nettoyage de l'ancien mode), `ROTATION_SECRETS.md`, `INSTALLATION_COMPLETE.md`, `PIPELINES_CI_CD.md`, `ETUDE_ROTATION_SECRETS.md`.

## [2026-11-22] ingest | ROTATION_SECRETS : méthode per-build

Nouvelle méthode `per-build` dans `secrets/inventory.yaml` pour les secrets régénérés à chaque build (`ephemere-secrets`, auparavant `manual` avec un `--record` sans objet) : `rotate-secrets.py --check` l'affiche « régénéré à chaque build » sans la compter en retard, la rotation et `--record` la refusent, l'inventaire n'admet aucune cible. Libellé « jamais tracée » remplacé par « aucune rotation journalisée ». Tests ajoutés dans `scripts/tests/test_rotation.py`.

## [2026-11-22] ingest | OPENBAO : sauvegarde du journal des rotations

La procédure de sauvegarde d'OpenBao inclut désormais une copie de `~/.config/rhdemo-rotation/journal.jsonl`, seule trace des dates de rotation lue par `rotate-secrets.py --check`. Sans elle, perdre le poste fait repasser tous les secrets en « aucune rotation journalisée ». L'audit d'OpenBao ne la remplace pas : beaucoup de rotations n'y passent pas, et il n'est gardé qu'environ 12 semaines. Mis à jour : `OPENBAO.md` (« Sauvegarde et restauration »), `ROTATION_SECRETS.md` (tâches récurrentes).

## [2026-11-22] lint | revérification des 16 docs dont une source a changé

41 avertissements « source modifiée » après la release 1.1.11 (squash `f2e0e31` : commits relus sur `evolutions-post-1.1.10`) et la migration OpenBao. `verifie_le` passé au 2026-11-22 sur les 16 docs.

Exacts sans correction : `DECISIONS.md` (hors une nuance), `INVENTAIRE_COMPOSANTS_OPEN_SOURCE.md`, `OBSERVABILITY_STACK_INTEGRATION.md`, `REGISTRY.md`, `TESTS_SECURITE_COUVERTURE.md`, `TRIVY_SECURITY_SCAN.md`, `index.md`.

Corrigés :
- `IMAGE_VERSIONS_MANAGEMENT.md` : images `openbao/openbao` et `sonarqube` (épinglée par digest, plus « par tag seulement »), ESO suivi par Renovate mais appliqué à la main.
- `RENOVATE_AUTOMERGE_CI.md` : credentials en références OpenBao, création par `openbao-setup.py jenkins`, PR ESO hors du chemin 1, SonarQube.
- `OWASP_DEPENDENCY_CHECK.md` : fixcve-auto dans Jenkins sur la base NVD de la CI (plus d'amorçage depuis l'hôte) ; extraits périmés du pom (11.1.1, `dataDirectory` sous `target/`), du stage Jenkins et des « Optimisations » remplacés par des renvois.
- `PIPELINES_CI_CD.md` : pas de tag `latest`, CD déclenchée par la CI avec `CI_BUILD_NUMBER` (digest du build), `imagePullPolicy` réel, signature Cosign par Transit, paramètres manquants, FixCVE dans les tableaux, ESO dans le schéma CD, Helm 4.
- `SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md` : droits ExternalSecret, Gateway API et `gateway.nginx.org` à la place d'`ingresses`, renvoi vers `rbac/README.md` pour `jenkins-infra-upgrader` (renvoi d'`OBSERVABILITY_STACK_INTEGRATION.md` corrigé en conséquence).
- `SECURITE_NETWORK_POLICY.md` : namespace `external-secrets` et sortie vers OpenBao (`ipBlock`, 8200), source ajoutée.
- `CERTIFICATS_WEB.md` : secret `rhdemo-tls-cert` retiré (plus créé depuis mars).
- `POSTGRESQL_BACKUP_CRONJOBS.md` : image `global.images.postgres` au lieu de `postgres:16-alpine`, commande de test avec le label autorisé par la NetworkPolicy.
- `TESTS_MUTATION.md` : versions de PIT suivies par Renovate.
- `DECISIONS.md` : moindre privilège précisé (`jenkins-deployer` / `jenkins-infra-upgrader`).

Code corrigé dans la foulée : `infra/stagingkub/scripts/validate-stagingkub.sh` contrôlait le secret `rhdemo-tls-cert`, qui n'existe plus ; il contrôle désormais `shared-tls-cert` dans `nginx-gateway`, le certificat réellement servi par le shared-gateway.

`infra/stagingkub/helm/rhdemo/README.md` (non suivi par le lint) réécrit : l'ancien tutoriel recopiait des templates périmés (Ingress `rhdemo-ingress` et `rhdemo-tls-cert` au lieu de Gateway API, namespace créé par le chart, images et structure de `values.yaml` anciennes). Il décrit désormais ce que le chart crée et ne crée pas (namespace, Gateway, TLS, Secrets ESO), les templates actuels, l'exposition et le déploiement par `RHDemo-CD`, avec renvois aux fichiers.

Corrigés aussi : `scripts/deploy.sh` (supprimé en décembre 2025) et le paramètre inexistant `DEPLOY_ENV` retirés de `CLAUDE.md` et `infra/ENVIRONMENTS.md` au profit de `RHDemo-CD` ; commentaires de `values.yaml` sans version NGF figée (renvoi à `NGF_VERSION`). Un doublon de la clé `networkPolicies` soupçonné dans `values.yaml` n'existait pas (erreur de lecture). Les mentions de `deploy.sh` dans `JENKINS-NETWORK-ANALYSIS.md` (historique) et `CICD_JENKINS_VS_FORGEJO_ACTIONS.md` (proposition) sont laissées telles quelles.

`infra/ENVIRONMENTS.md` réaligné : environnement « none » et Ingress Nginx retirés, environnements dev et jenkins-docker ajoutés, tableau des ports et URLs avec le fichier source de chacun (NodePort 32616 et non 30443), schémas ephemere et stagingkub (Gateway API, ESO, Cilium), comparaison secrets/réseau/données/sauvegardes à jour, image de l'application construite par le `Dockerfile` (plus Paketo), tableau de performances non mesuré supprimé.

## [2026-11-22] lint | inventaire des scripts bash et Python

87 scripts versionnés passés en revue (références dans la documentation et dans le code). Les modules de `fixcve_lib/` et `rotation_lib/` sont tous importés ; les autres points d'entrée sont cités par une doc active ou un README, sauf :
- supprimés : `infra/ephemere/nginx/generate-certs.sh` (doublon mort : nginx lit `nginx.crt` produit par `ephemere/generate-certs.sh`), `infra/stagingkub/scripts/test-deploy-helm.sh` (débogage temporaire, tag `latest` disparu, contournait Cosign), `migrate-postgresql-{rhdemo,keycloak}.sh` (migration PostgreSQL 16 → 18 faite ; restent dans l'historique Git). Leurs mentions dans `MIGRATION_HELM4_KUB1.36.md` et `SPRING_BOOT_4_MIGRATION.md` (historiques) sont laissées ;
- documentés : `clean-jenkins-agents.sh` comme recours manuel au watchdog (README jenkins-docker, dépannage n° 5) ; `clean-cluster.sh`, `validate-stagingkub.sh`, `init-keycloak-stagingkub.sh`, `helm-unlock.sh`, `deploy-grafana-dashboard.sh`, `test-network-policies.sh`, `install-external-secrets.sh`, `rbac-preflight-check.sh` et `apply-networkpolicies.sh` ajoutés au tableau des fichiers du README stagingkub ;
- corrigé : `init-ephemere.sh`, qui n'existe pas, cité par `CLAUDE.md` et `infra/ENVIRONMENTS.md` (ephemere n'est construit que par `Jenkinsfile-CI`) ; README ephemere réaligné (plus de Paketo ni PostgreSQL 16, mot de passe admin Keycloak tiré par le build, actuator bloqué par nginx) ;
- sécurité : `infra/ephemere/.gitignore` protégeait l'ancien `nginx/ssl/` mais pas `certs/`, où `generate-certs.sh` écrit la clé privée `nginx.key` : `certs/*` désormais ignoré.

`PARAMETRAGE-APPLICATIF-AVEC-KUB.md` revérifié (seuls des commentaires de `values.yaml` ont changé).

README stagingkub, méthodes de déploiement : la méthode 1 dit que `RHDemo-CD` est déclenché par la CI ; la méthode 2 (déploiement Helm direct d'une image construite et poussée à la main, non signée, version en dur) devient un redéploiement de diagnostic d'une image déjà publiée, après la même vérification Cosign que `Jenkinsfile-CD` (commandes testées sur le registre : `1.1.12-SNAPSHOT-1087` vérifiée, `1.1.11-RELEASE` refusée car signée avant la clé Transit).

Reste ouvert : le registre garde 345 tags de signature Cosign (`sha256-…`) et un ancien tag `latest` ; le nettoyage SNAPSHOT de `Jenkinsfile-CI` supprime les images mais pas leurs signatures.

## [2026-11-22] ingest | nettoyage du registre : signatures Cosign et garbage collection

Stage `🧹 Nettoyage Registry SNAPSHOT` de `Jenkinsfile-CI` corrigé, trois défauts constatés sur le registre (358 tags pour `rhdemo-api`, 22,8 Go) :
- les signatures Cosign (tag `sha256-<digest>`, index OCI) des SNAPSHOT supprimés n'étaient jamais retirées : nouvelle passe qui supprime toute signature dont le digest ne correspond plus à aucune image taguée (334 orphelines sur 345 au premier passage) ; les 11 signatures des images restantes sont conservées ;
- le garbage collection visait `/etc/docker/registry/config.yml` (`registry:2`) : avec `registry:3` la commande échouait, masquée par un `grep -c` qui concluait « aucun blob à supprimer » ; 1 704 blobs en attente. Chemin `/etc/distribution/config.yml`, échec désormais affiché ;
- le stage sortait (`exit 0`) quand il y avait 3 SNAPSHOT ou moins, sautant le garbage collection.

Testé sur le registre réel avec suppressions et garbage collection neutralisés. `PIPELINES_CI_CD.md` mis à jour.

Manifest `sha256:a01e4457…` supprimé à la main du registre : il portait l'ancien tag `latest` (plus publié par la CI) et `1.1.2-RELEASE` (non signée, trop ancienne pour servir). Ses blobs seront libérés par le garbage collection du prochain build CI.

## [2026-11-23] ingest | fixcve-auto après le passage dans Jenkins

Restes de l'ancien mode local retirés : section « Bascule depuis l'ancien cron » de [FIXCVE_AUTO.md](FIXCVE_AUTO.md) (revérifié), section « fixcve-auto : nettoyage de l'ancien mode » d'[OPENBAO.md](OPENBAO.md), avis de fin de `fixcve-install.sh`, mentions du cron dans le README racine et les commentaires du poller, AppRole `fixcve` pris en exemple dans `tests/test_openbao.py`. Les docs `historique` et l'étude [ETUDE_FIXCVE_DANS_JENKINS.md](etudes/ETUDE_FIXCVE_DANS_JENKINS.md) sont inchangés.

## [2026-11-23] lint | état de la rotation des secrets

[ETUDE_ROTATION_SECRETS.md](etudes/ETUDE_ROTATION_SECRETS.md) revérifié avec `rotate-secrets.py --check`, le journal local des rotations et les commits depuis le 2026-11-16. Mentions périmées corrigées (2FA des bots activée le 2026-11-17, #3, #4 et #7 renouvelés le 2026-11-17 puis le 2026-11-22 dans OpenBao, modules de `rotation_lib/`). Nouvelle section « État au 2026-11-23 » : 13 secrets sans rotation journalisée, dont 4 créés neufs avec OpenBao mais non tracés (le `secret_id` Cosign #21 l'est sous un ancien identifiant, alors qu'il expire au bout de 100 jours). Reste à faire complété : rattrapage du journal, renouvellement des secrets jamais renouvelés, clé AGE encore présente sur le poste, cron de `--check` non installé.

## [2026-11-23] ingest | secrets bloquants dans `rotate-secrets.py --check`

`--check` et `--list` ajoutent « (bloquant) » aux secrets qui cessent de fonctionner faute de rotation à temps : champs `blocking` et `lifetime_days` de `secrets/inventory.yaml`, posés sur les `secret_id` AppRole (#20, #21, 100 jours), la clé GPG de Renovate (#7, 2 ans) et le token SonarQube (#14, 1 an, procédure fixant cette durée). Un secret bloquant de durée connue passe en retard 14 jours avant son expiration si elle précède la période de sa criticité, puis « EXPIRÉ » ; la dernière ligne compte les bloquants en retard. Validation de l'inventaire et tests ajoutés. [ROTATION_SECRETS.md](ROTATION_SECRETS.md) revérifié, [ETUDE_ROTATION_SECRETS.md](etudes/ETUDE_ROTATION_SECRETS.md) complété.

## [2026-11-23] ingest | contenu de KeePassXC

[ROTATION_SECRETS.md](ROTATION_SECRETS.md), « Où vivent les secrets » : la ligne KeePassXC ajoute les codes de récupération 2FA des bots et du compte personnel, le mot de passe de l'interface admin de SonarQube (changé en phase 0, emplacement jamais documenté), la copie papier de la clé de déverrouillage, et précise que le jeton root d'OpenBao n'y est pas gardé. [OPENBAO.md](OPENBAO.md), installation à blanc : le jeton root copié dans KeePassXC à l'étape 4 est à supprimer après `revoke-root` (étape 11).

## [2026-11-23] ingest | rotation des kubeconfigs et des certificats TLS

[ROTATION_SECRETS.md](ROTATION_SECRETS.md) : nouvelle section « Kubeconfigs et certificats », qui enchaîne en un seul passage d'`init-stagingkub.sh` les deux kubeconfigs de Jenkins et le certificat du Gateway (suppression préalable de `certs/tls.*`, sans quoi le certificat est conservé), plus la procédure du certificat du registry, non encore éprouvée (copie dans `/etc/docker/certs.d`, redémarrage du registry, recopie dans le nœud kind). Procédure `tls-keys` de `secrets/inventory.yaml` corrigée (elle ne disait pas de supprimer les certificats existants) ; procédures des kubeconfigs renvoyant au passage commun.

## [2026-11-23] ingest | sortes de rotation dans `rotate-secrets.py --list`

`--list` affiche la criticité en toutes lettres et une colonne « rotation » : sorte (automatique, semi-manuelle, manuelle, à chaque build, prévue), méthode de l'inventaire entre parenthèses, « , bloquant » le cas échéant. Correspondance unique `METHOD_KINDS` dans `rotation_lib/inventory.py`, contrôlée par un test (toute méthode doit avoir une sorte) ; commentaire de `secrets/inventory.yaml` aligné. [ROTATION_SECRETS.md](ROTATION_SECRETS.md) et §3.4 d'[ETUDE_ROTATION_SECRETS.md](etudes/ETUDE_ROTATION_SECRETS.md) emploient les mêmes termes ; corrigé au passage : `--list` n'affiche pas les procédures manuelles, c'est `rotate-secrets.py <id>` qui le fait.

## [2026-11-23] ingest | rotation automatisée des kubeconfigs de Jenkins

Nouvelle méthode `k8s-sa-token` de `rotate-secrets.py` (`rotation_lib/k8s.py`) pour `kubeconfig-stagingkub` et `kubeconfig-stagingkub-infra-upgrader` : Secret de token daté, vérification du nouveau token depuis le poste (`auth whoami`, droits `allowed`/`denied` de l'inventaire), kubeconfig poussé en mémoire dans le credential Jenkins (créé s'il manque), anciens Secrets supprimés. Sans interruption de la CD, réversible avant propagation, plus aucun kubeconfig sur le disque. `init-stagingkub.sh` délègue au script (`--if-missing`) au lieu de générer les kubeconfigs en bash ; Secrets au nom fixe retirés des manifestes `rbac/` ; `rbac/setup-jenkins-rbac.sh` et `infra/stagingkub/jenkins-kubeconfig/README.md` supprimés (ce dernier retiré de l'index). Testé par un faux kubectl et, sur le cluster réel, par un cycle création, vérification, suppression d'un token temporaire pour chaque compte.

Constat de sécurité (par `kubectl auth can-i`, sans exploitation) : `jenkins-deployer` peut créer un token pour `jenkins-infra-upgrader` (Secret dans le même namespace), qui peut en créer un pour un compte de `kube-system` aux droits étendus. Consigné dans [SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md](SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md) (« Limite connue ») et [ETUDE_ROTATION_SECRETS.md](etudes/ETUDE_ROTATION_SECRETS.md) (§1.3, reste à faire n° 5), non corrigé. Trois contrôles de refus d'`init-stagingkub.sh` pour `jenkins-infra-upgrader` sont faux depuis l'élargissement documenté de son ClusterRole et affichent un avertissement à chaque passage.

Docs mises à jour : [SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md](SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md) (revérifié), [ROTATION_SECRETS.md](ROTATION_SECRETS.md), [ETUDE_ROTATION_SECRETS.md](etudes/ETUDE_ROTATION_SECRETS.md) (§4.4, phases 2 et 4, décision : tokens à durée limitée abandonnés), [INSTALLATION_COMPLETE.md](INSTALLATION_COMPLETE.md), READMEs `rbac/`, stagingkub et jenkins-docker, QUICKSTART, commentaire JCasC.

## [2026-11-23] ingest | namespace dédié pour jenkins-infra-upgrader, garde des PR Renovate d'infra

Suite du constat de création de tokens par Secret, après vérification que les corrections ne touchent pas aux règles élargies pour les composants d'infra :
- **Namespace dédié** `jenkins-infra` (Pod Security `restricted` en `enforce`, aucune charge) pour `jenkins-infra-upgrader` : sujets des bindings de `rbac/jenkins-infra-upgrader-*` mis à jour, impersonations d'`init-stagingkub.sh` et inventaire de rotation alignés. Appliqué sur le cluster : `jenkins-deployer` n'a aucun droit dans `jenkins-infra` (Secrets, Deployments, pods : refusés), le nouveau compte garde ses droits, l'ancien les a perdus. Ferme la remontée de la CD vers ce compte (Secret de token ou pod avec `serviceAccountName`).
- **Garde des PR d'infra** dans `Jenkinsfile-Renovate` : `infra/stagingkub/scripts/renovate-infra-gate.sh`, pris sur la branche de base, n'ouvre le credential d'infra au script de la PR que si le diff se limite aux lignes `VAR="version"` des `install-or-upgrade-*.sh` et, pour NGF, au manifeste des CRD identique à celui que retélécharge le script de vendoring de la base. Sinon, pas d'exécution ni de fusion automatique, commentaire de revue manuelle. Tests : `scripts/tests/test_renovate_infra_gate.py` ; montées NGF 2.8.0 et 2.8.1 de l'historique validées avec le vrai vendoring.

`jenkins-infra-upgrader` reste équivalent à un administrateur du cluster (DaemonSet Cilium, règles miroir `secrets` et `statefulsets`), irréductible sans casser les montées. Pod Security en `enforce` sur `rhdemo-stagingkub` reste ouvert : il refuserait PostgreSQL et les sauvegardes (simulation côté serveur). Docs : [SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md](SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md), [RENOVATE_AUTOMERGE_CI.md](RENOVATE_AUTOMERGE_CI.md) (revérifié, « Garde des PR d'infra »), [PIPELINES_CI_CD.md](PIPELINES_CI_CD.md), [ETUDE_ROTATION_SECRETS.md](etudes/ETUDE_ROTATION_SECRETS.md), `rbac/README.md`.

## [2026-11-23] ingest | mode `--emergency` de `rotate-secrets.py`

Rotation d'urgence de tout le périmètre (phase 3 de l'étude) : ordre d'urgence (exposition puis criticité), confirmation unique, révocation de l'ancien secret **avant** la création du nouveau pour les tokens et la clé GPG Codeberg, les `secret_id` AppRole et les tokens Kubernetes, révocation sans question de tous les tokens des comptes bots, procédures manuelles affichées une à une et tracées quand elles sont faites, bilan final (renouvelés, échecs, restant à faire ; code retour 1 s'il en reste). `--compromised` passe d'abord la nouvelle liste `emergency_first` de l'inventaire (mot de passe `admin` de Jenkins, `secret_id` AppRole de Jenkins) ; nouveau champ `session: jenkins` : le script redemande le mot de passe admin après sa procédure. Tests : `scripts/tests/test_emergency_rotation.py`. Docs : [ROTATION_SECRETS.md](ROTATION_SECRETS.md) (« Rotation d'urgence »), [ETUDE_ROTATION_SECRETS.md](etudes/ETUDE_ROTATION_SECRETS.md) (§3.2, §3.3, phase 3, reste à faire n° 6).

## [2026-11-24] ingest | fixcve-auto : montées Maven selon le BOM Spring Boot, nettoyage des surcharges

Incident du build #1097 : CVE-2026-59414 (`spring-boot-security` 4.1.2, CVSS 9.1) bloquée comme « sans correctif » alors que Spring Boot 4.1.3 la corrige. Cause : un module de Spring Boot a une version écrite en dur dans le BOM, que `managing_property` ignorait ; le rattachement par préfixe de groupe le reliait au BOM de Spring Framework (montée vers `spring-framework.version = 4.1.3` évitée par chance : la version s'y nomme `4.1.3.RELEASE`) ; la cause de l'échec était écrasée dans le journal. Corrigé dans `fixcve_lib/edits.py` : montée du parent pour les modules de Spring Boot, BOM importé retenu seulement s'il liste l'artefact, épinglage `<dependencyManagement>` pour tout artefact hors BOM, nettoyage automatique des surcharges « Fix » devenues inutiles (propriétés : comparaison au BOM ; épinglages : résolution Maven sans eux). `policy.py` garde la cause d'échec et compte un blocage avec correctif publié comme défaut (`tooling`). Tests : `scripts/tests/test_fixcve_maven_bom.py`. L'incident est laissé ouvert pour servir de test réel au prochain cycle. Doc : [FIXCVE_AUTO.md](FIXCVE_AUTO.md) (« Montées de version », table de décision).

## [2026-11-24] ingest | fixcve-auto : CVE nouvelles du rescan local traitées dans le cycle

Suite de l'incident #1097 : le correctif (Spring Boot 4.1.3) amenait Tomcat 11.0.27, touché par CVE-2026-116830 que Dependency-Check ne détecte pas sur 11.0.25. La vérification locale ne signalait une CVE nouvelle que sur un paquet monté par le cycle : rien avant le push, rollback par la CI, puis même correctif au cycle suivant. Désormais `verify.py` renvoie toute CVE nouvelle (`new_findings`, format de `detected.json`) et `fixcve-auto-poll.sh` l'ajoute au cycle, relance recherche et classification et réapplique une fois. Test : `test_apply_verify.VerifyTest.test_1102_cve_nouvelle_par_ricochet_retraitee`. Doc : [FIXCVE_AUTO.md](FIXCVE_AUTO.md), [FIXCVE_AUTO_INCIDENTS.md](FIXCVE_AUTO_INCIDENTS.md).

## [2026-11-24] ingest | fixcve-auto : rescan local avec OSS Index

Builds #1106 et #1107 : le retraitement des CVE nouvelles n'a rien vu, car le rescan Dependency-Check local de fixcve désactivait OSS Index (quota) alors que la CI l'interroge ; CVE-2026-116830 sur Tomcat 11.0.27 n'est reliée à la version que par OSS Index (fiche NVD sans plages de versions). `Jenkinsfile-FixCVE` passe désormais le credential `ossindex-credentials`, et `verify.py` active OSS Index comme en CI (`.mvn/ci-settings.xml`) quand le compte est présent. Doc : [FIXCVE_AUTO.md](FIXCVE_AUTO.md), [FIXCVE_AUTO_INCIDENTS.md](FIXCVE_AUTO_INCIDENTS.md).

## [2026-11-24] lint | ETUDE_FIXCVE_DANS_JENKINS.md en historique

Passage de fixcve-auto dans Jenkins validé par un cycle réel complet (builds CI #1110 et #1111, `RHDemo-FixCVE` #86 : correctif poussé par le bot puis validé par la CI). [ETUDE_FIXCVE_DANS_JENKINS.md](etudes/ETUDE_FIXCVE_DANS_JENKINS.md) passe en `historique`. Contrôle des restes de la migration : dépôt déjà nettoyé le 2026-11-23 (commit `6d8f628`), poste sans ligne fixcve dans la crontab ni répertoire `~/.config/rhdemo-fixcve`.

## [2026-11-25] ingest | renovate-github-token dans l'inventaire des rotations

Token GitHub de Renovate expiré (401 sur github.com, échec des lookups `github-releases` : NGF, Maven, Helm, Cosign). Ajouté à `secrets/inventory.yaml` (n° 25, `manual-value` vers `kv/jenkins/renovate-github-token`, bloquant, 365 jours) pour que `rotate-secrets.py --check` signale son expiration. [ROTATION_SECRETS.md](ROTATION_SECRETS.md) mis à jour.

## [2026-11-25] ingest | gitIgnoredAuthors Renovate et épinglage de la base SonarQube

Dashboard Renovate : les PR synchronisées par le job (merge signé `ci-bot@leuwen-lc.fr`) passaient en « PR Edited (Blocked) ». Auteur ajouté à `gitIgnoredAuthors` de `renovate.json` ([RENOVATE_AUTOMERGE_CI.md](RENOVATE_AUTOMERGE_CI.md)). Base de SonarQube (`infra/jenkins-docker/docker-compose.yml`) épinglée par digest sur `postgres:18.4-alpine3.22`, comme les autres environnements : le tag flottant `18-alpine` exposait le volume persistant à une montée majeure (PR postgres v19) ([IMAGE_VERSIONS_MANAGEMENT.md](IMAGE_VERSIONS_MANAGEMENT.md)).

## [2026-11-25] restructure | Séparation des études dans docs/etudes

La documentation opérationnelle à jour (`actif`, `journal`) reste dans `docs/` ; les études (migrations, refontes, nouvelles fonctionnalités) passent dans `docs/etudes/` : les 18 docs `historique` et les 4 `proposition` (CICD_JENKINS_VS_FORGEJO_ACTIONS, ETUDE_ROTATION_SECRETS, IMPACT_CLEAN_ARCHITECTURE, TESTS_FRONTEND_UNITAIRES), déplacés par `git mv`. Toute nouvelle étude se crée dans `docs/etudes/`. Journaux d'audit et FIXCVE_AUTO_INCIDENTS laissés dans `docs/` pour l'instant.

Exception assumée à l'immuabilité : dans ce journal et dans les docs `historique`, seules les **cibles des liens** et les chemins `docs/X.md` ont été réécrits (aucun texte modifié), par un script mécanique. Mêmes corrections de chemins dans les docs actifs, l'index, le CHANGELOG et les commentaires du code et de l'infra (Jenkinsfile, casc, RBAC, scripts, `inventory.yaml`, `sonar-project.properties`, `.trivyignore.yaml`). Non modifiés : `SECURITY_ADVISORIES.md` (fixcve-auto), et `renovate.json` (mention inerte de `docs/STAGINGKUB_REBUILD_PIPELINE.md`, laissée pour éviter un cherry-pick sur `master`). `docs-lint.py` parcourt `etudes/` et vérifie le rangement par statut (test ajouté). [index.md](index.md) : sections renommées, ETUDE_FIXCVE_DANS_JENKINS (historique) sortie des propositions, règles de rangement ; `CLAUDE.md` et le skill `docs-lint` mis à jour.

## [2026-11-25] restructure | Audits de sécurité dans docs/etudes

[SECURITE_RHDEMO_AUDIT_20260424_REMEDIE.md](etudes/SECURITE_RHDEMO_AUDIT_20260424_REMEDIE.md) et [SECURITE_RHDEMO_AUDIT_20260522_REMEDIE.md](etudes/SECURITE_RHDEMO_AUDIT_20260522_REMEDIE.md) passent de `journal` à `historique` (audits clos, remédiations faites) et sont déplacés dans `docs/etudes/`. Liens mis à jour dans [index.md](index.md) (section des études terminées) et `CHANGELOG.md`.

## [2026-11-25] lint | Documents hors docs/ dans le contrôle

`docs-lint.py` contrôle désormais les documents hors `docs/` référencés par l'index : liens relatifs toujours vérifiés ; frontmatter facultatif, soumis aux mêmes contrôles que dans `docs/` s'il est présent (statut identique à l'index, sources, fraîcheur). Test ajouté. Frontmatter posé sur les trois README d'infra les plus vivants : `infra/ENVIRONMENTS.md`, `infra/jenkins-docker/README.md`, `infra/stagingkub/README.md` (`verifie_le` = date de leur dernier commit, pour que les sources modifiées depuis soient signalées).

Écarts trouvés et corrigés : dans `infra/jenkins-docker/README.md`, liens morts vers `TEST_NVD_API_KEY.md` (supprimé, renvoi vers [OWASP_DEPENDENCY_CHECK.md](OWASP_DEPENDENCY_CHECK.md)) et `../Jenkinsfile` (renvoi vers [PIPELINES_CI_CD.md](PIPELINES_CI_CD.md)), versions recopiées et périmées (Maven 3.9.12, PostgreSQL 16) remplacées par un renvoi aux fichiers sources ; dans `infra/stagingkub/scripts/README-INIT-KEYCLOAK.md`, lien vers `Jenkinsfile-CD` mal relatif. Ajoutés à l'index : `CONTRIBUTING.md`, `SECURITY.md` et le README des tests `springconfig/` ; mentions périmées de SOPS remplacées par OpenBao dans `SECURITY.md` et `CONTRIBUTING.md`.

## [2026-11-25] lint | Suppression du README des tests springconfig

`src/test/java/fr/leuwen/rhdemoAPI/springconfig/README.md` supprimé (et retiré de l'index) : doublon périmé de [TESTS_SECURITE_COUVERTURE.md](TESTS_SECURITE_COUVERTURE.md) (classe `SecurityConfigCspDynamicTest` disparue, deux classes de test absentes, nombre de tests faux, chemin absolu de poste). Recherche d'autres doublons : voir les points ouverts ci-dessous, en attente de décision. Ouverts : NetworkPolicies (doc + README), RBAC Jenkins (doc + README), comparaison ephemere/stagingkub (trois occurrences), docs de routes frontend (deux fichiers), `.github/copilot-instructions.md` (doublon périmé de `CLAUDE.md`).

## [2026-11-25] lint | Résorption des doublons de documentation

- `.github/copilot-instructions.md` supprimé : consignes d'assistant IA en doublon de `CLAUDE.md` et périmées (Spring Boot 3.5.5, Java 21).
- `frontend/GUIDE_NAVIGATION.md` et `frontend/ROUTES_CONFIGURATION.md` fusionnés dans `frontend/NAVIGATION.md` : principe du préfixe `/front` et organisation des écrans, sans recopier la table des routes (renvoi à `router/index.js`) ni les ports (renvoi à `ENVIRONMENTS.md`). L'ancien guide décrivait une barre de navigation globale qui n'existe plus.
- `infra/stagingkub/README.md` : les deux tables de comparaison avec ephemere sont remplacées par un renvoi à `ENVIRONMENTS.md` ; le tableau de versions (Kubernetes, Cilium, NGF, PostgreSQL, Keycloak) et les versions du schéma d'architecture sont remplacés par un renvoi aux fichiers sources (`kind-config.yaml`, `scripts/components/`, `helm/rhdemo/values.yaml`).
- NetworkPolicies : [SECURITE_NETWORK_POLICY.md](SECURITE_NETWORK_POLICY.md) garde la conception (flux, matrice, Cilium, flux externes) et reçoit les flux Prometheus vers kubelet/CoreDNS et AlertManager qui n'étaient que dans le README ; `infra/stagingkub/networkpolicies/README.md` garde l'exploitation et reçoit les tests de connectivité et de blocage et le dépannage complet du doc (fusionné avec le sien).
- RBAC Jenkins : la section `jenkins-deployer` de `infra/stagingkub/rbac/README.md` renvoie à [SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md](SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md) ; le README garde le détail de `jenkins-infra-upgrader`.

## [2026-11-25] ingest | Rotation des accès en lecture seule

- `secrets/inventory.yaml` : ajout de `dockerhub-renovate-readonly` (#26, OpenBao, bloquant, 365 jours), `nvd-api-key` (#27) et `ossindex-credentials` (#28) (credentials Jenkins), en `manual-value`, criticité M. Seul le mot de passe est remplacé, l'identifiant est conservé.
- [ETUDE_ROTATION_SECRETS.md](etudes/ETUDE_ROTATION_SECRETS.md) §1.2 : ces accès ne sont plus hors périmètre. [ROTATION_SECRETS.md](ROTATION_SECRETS.md) : tâches récurrentes complétées.

## [2026-11-25] ingest | Étude d'isolation des règles métier de fixcve-auto

- Nouvelle étude [FIXCVE_REGLES_METIER.md](etudes/FIXCVE_REGLES_METIER.md) (proposition) : inventaire des règles dispersées (seuil CVSS en 4 copies, liste d'images en 3 copies, type de composant recalculé dans 6 modules, règles de cycle dans `fixcve-auto-poll.sh`) et propositions P1 à P4.
- Puis ajout de la section 3 : impact d'une réécriture complète du poller en Python (périmètre, bénéfices, risques, bascule en parallèle) ; recommandée seulement après P3.
- Puis ajout de la section 4 : hypothèse d'une réécriture complète en Java (module Maven séparé, dépendances et circularité, comparaison des trois options).

## [2026-11-25] ingest | Isolation des règles métier de fixcve-auto (P1 à P4)

- Code : `fixcve_lib/rules.py` (seuils, images, natures de composant, constantes de cycle), `fixcve_lib/cycle.py` et `fixcve-cycle.py` (règles de cycle du poller, mémoire unique `same_cause`), `policy.decide` ; `fixcve-auto-poll.sh` n'exécute plus que les effets.
- [FIXCVE_AUTO.md](FIXCVE_AUTO.md) : organisation des règles, anti-boucles (`same_cause`), tests. [FIXCVE_AUTO_INCIDENTS.md](FIXCVE_AUTO_INCIDENTS.md) : trois lignes ajoutées (rejeu des règles de cycle, recherche d'identifiant #972, nature du composant #812). [FIXCVE_REGLES_METIER.md](etudes/FIXCVE_REGLES_METIER.md) : bilan en tête, reste en `proposition` jusqu'à la validation `DRY_RUN`.

## [2026-11-25] ingest | Replay d'un build précis en DRY_RUN

- `fixcve-state.sh replay <N>` avec `DRY_RUN` : le poller traite le build N (variable `FIXCVE_REPLAY_BUILD`, ignorée hors DRY_RUN) au lieu du dernier build terminé, phase B sautée. [FIXCVE_AUTO.md](FIXCVE_AUTO.md) : ligne « Rejouer un build » complétée. Tests : `test_poll_smoke`.

## [2026-11-25] ingest | Propriété du BOM déjà fournie (replay DRY_RUN du #1097)

- `edits.maven_upgrade` : une propriété non surchargée dans `pom.xml` n'est plus posée quand le BOM du parent actuel fournit déjà la cible (`already`). [FIXCVE_AUTO.md](FIXCVE_AUTO.md) : règle Maven complétée. [FIXCVE_AUTO_INCIDENTS.md](FIXCVE_AUTO_INCIDENTS.md) : ligne ajoutée.

## [2026-11-25] ingest | Réécriture du poller fixcve-auto en Python

- Tests de caractérisation `tests/test_poller.py` validés sur le poller Bash, puis réécriture : `fixcve-auto.py`, `fixcve_lib/poller.py`, `jenkins.py`, `gitops.py`. Supprimés : `fixcve-auto-poll.sh`, `fixcve-git-sync.sh`, `fixcve-state.sh`, `fixcve-cycle.py`. Jeton Jenkins en en-tête HTTP (plus en argument de `curl`), `python3-yaml` ajouté à l'image de l'agent.
- `Jenkinsfile-FixCVE` lance `fixcve-auto.py` ; `Jenkinsfile-CI` gagne le stage « Tests des scripts » (`run-all.sh`).
- [FIXCVE_REGLES_METIER.md](etudes/FIXCVE_REGLES_METIER.md) : bilan, section 3.5 (réalisation sans fonctionnement en parallèle), décisions prises. [FIXCVE_AUTO.md](FIXCVE_AUTO.md) : architecture et tests. [PIPELINES_CI_CD.md](PIPELINES_CI_CD.md) : nouveau stage. [FIXCVE_AUTO_INCIDENTS.md](FIXCVE_AUTO_INCIDENTS.md) : trois lignes ajoutées.
- Frontmatter seul de [ETUDE_FIXCVE_DANS_JENKINS.md](etudes/ETUDE_FIXCVE_DANS_JENKINS.md) et [ETUDE_OPENBAO.md](etudes/ETUDE_OPENBAO.md) (historiques, contenu inchangé) : source supprimée `fixcve-auto-poll.sh` remplacée par son successeur `fixcve_lib/poller.py`.

## [2026-11-25] ingest | OpenBao au démarrage de Jenkins, post de la CI sans agent

- `start-jenkins.sh` démarre OpenBao s'il est installé et signale son état (scellé, non initialisé). `Jenkinsfile-CI` : le `post { always }` ne lance plus le nettoyage quand aucun stage n'a tourné (échec à l'ouverture d'un credential OpenBao), ce qui masquait la vraie cause. [README de jenkins-docker](../infra/jenkins-docker/README.md) : paragraphe des secrets des pipelines.

## [2026-11-25] restructure | FIXCVE_REGLES_METIER passée en historique

- [FIXCVE_REGLES_METIER.md](etudes/FIXCVE_REGLES_METIER.md) : `historique` après les replays `DRY_RUN` du poller Python (#1100 et #1102 conformes, #1097 supprimé par la rétention de Jenkins). Replay d'un build supprimé : message explicite ([FIXCVE_AUTO.md](FIXCVE_AUTO.md)).
- Contrôle : [FIXCVE_AUTO.md](FIXCVE_AUTO.md) et [OWASP_DEPENDENCY_CHECK.md](OWASP_DEPENDENCY_CHECK.md) disaient encore le rescan local sans OSS Index (corrigé le 2026-11-24) ; [OPENBAO.md](OPENBAO.md) : credentials partagés de fixcve-auto ; [INSTALLATION_COMPLETE.md](INSTALLATION_COMPLETE.md) vérifié sans changement.

## [2026-11-25] ingest | Job RHDemo-Scripts : tests et SonarQube des scripts hors de la CI

- Les tests des scripts (`run-all.sh`) quittent `Jenkinsfile-CI` pour le job `RHDemo-Scripts` ([PIPELINES_CI_CD.md](PIPELINES_CI_CD.md)) : un défaut d'un script ne bloque plus la livraison de l'application. Analyse SonarQube non bloquante (projet `rhdemo-scripts`), couverture mesurée jusque dans les sous-processus. Avant la première analyse, issues du profil Sonar way Python corrigées (contrôles du plugin de l'image SonarQube exécutés en local), sauf la complexité cognitive (S3776).
- Mis à jour : [FIXCVE_AUTO.md](FIXCVE_AUTO.md), [README de jenkins-docker](../infra/jenkins-docker/README.md).

## [2026-11-25] lint | TESTS_SECURITE_COUVERTURE : exclusions SonarQube jamais appliquées

- `sonar-project.properties` supprimé : la CI analyse `rhdemo-api` par le scanner Maven, qui ne lit pas ce fichier (et ses exclusions `multicriteria` sans `resourceKey` auraient fait échouer l'analyse). Ses exclusions de couverture n'ont donc jamais été appliquées, la Quality Gate passant sans elles. [TESTS_REFONTE.md](etudes/TESTS_REFONTE.md) (historique) : frontmatter seul, source supprimée retirée.
- [TESTS_SECURITE_COUVERTURE.md](TESTS_SECURITE_COUVERTURE.md) : section des exclusions remplacée par la mesure réelle, `SpaCsrfTokenRequestHandlerTest` (4 tests) ajouté au tableau, chiffre « > 95 % sur le périmètre mesuré » retiré.

## [2026-11-25] ingest | RHDemo-Scripts : exclusions d'issues SonarQube retirées

- Les exclusions `sonar.issue.ignore.multicriteria` de `Jenkinsfile-Scripts` (`ruleKey=*`, `resourceKey=**/*`, plus une clé `severity` que SonarQube ignore) masquaient toutes les issues de `rhdemo-scripts` : retirées. Le filtrage par sévérité relève de la Quality Gate ([PIPELINES_CI_CD.md](PIPELINES_CI_CD.md)).

## [2026-11-25] ingest | RHDemo-Scripts : issues de la première analyse SonarQube

- Fichiers secrets temporaires de la rotation (kubeconfig de vérification, trousseau GPG) : `XDG_RUNTIME_DIR` (en mémoire, privé à l'utilisateur) avant `/dev/shm` ([SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md](SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md)). Expressions régulières à retour arrière coûteux réécrites ; regex de validation en `re.ASCII` (`\d` n'accepte plus de chiffres Unicode). Tests : un seul appel par bloc `assertRaises`, helpers communs en mixins. Restent les issues de complexité cognitive (S3776).

## [2026-12-01] ingest | fixcve-auto : erreurs réseau transitoires de git

- Passage #300 de `RHDemo-FixCVE` en échec sur un 504 de Codeberg au `git fetch`. `fetch`/`push` rejoués sur erreur réseau transitoire ; un push refusé pour une autre raison qu'origin ayant avancé n'est plus annoncé comme tel ni suivi d'un rejeu ([FIXCVE_AUTO.md](FIXCVE_AUTO.md), [FIXCVE_AUTO_INCIDENTS.md](FIXCVE_AUTO_INCIDENTS.md)).

## [2026-12-05] ingest | springdoc dans le profil Maven dev, RBAC kube-prometheus-stack 94

- springdoc-openapi (et le DOMPurify de swagger-ui) sort des dépendances par défaut de `pom.xml` pour le profil Maven `dev` : absent du jar, des images et de l'analyse Dependency-Check de la CI ([DECISIONS.md](DECISIONS.md), [infra/dev/README.md](../infra/dev/README.md)). Fait suite au blocage fixcve-auto du build #1157 (CVE-2026-144292, CVSS 10, acceptée par décision humaine). Les exclusions DOMPurify de `owasp-suppressions.xml` (CVE-2026-116803, CVE-2026-116804, CVE-2026-144292) et les blocs `springdoc.*.enabled: false` de `application-ephemere.yml` et `application-stagingkub.yml` sont retirés, devenus sans objet.
- `jenkins-infra-upgrader` : `alertmanagerconfigs/status` ajouté au miroir des règles du ClusterRole de Prometheus Operator, requis par kube-prometheus-stack ≥ 93 (garde-fou de non-escalade RBAC).

## [2026-12-05] ingest | Renovate : limites de création de PR relevées

- `renovate.json` : `prHourlyLimit: 8` et `prConcurrentLimit: 15` (au lieu de 2 et 10 hérités de `config:recommended`). Avec un passage par jour, la limite horaire plafonnait la création à 2 PR par jour et laissait des lignes « rate-limited » dans le tableau de bord ([RENOVATE_AUTOMERGE_CI.md](RENOVATE_AUTOMERGE_CI.md)).

## [2026-12-05] ingest | Redirections relatives en 303 après Spring Boot 4.2

- Spring Boot 4.2 active par défaut `server.tomcat.servlet.use-relative-redirects` : derrière le proxy, la redirection vers la connexion passe de 302 absolu à 303 relatif, ce qui faisait échouer le healthcheck Nginx HTTPS de `Jenkinsfile-CI`.
- Choix conservé et explicité dans `application.yml` ; healthchecks étendus au code 303 ; raison consignée dans [DECISIONS.md](DECISIONS.md#pourquoi-des-redirections-relatives-en-303-).
- Commentaires `server.forward-headers-strategy` (`application-ephemere.yml`, `application-stagingkub.yml`) et [PARAMETRAGE-APPLICATIF-AVEC-KUB.md](PARAMETRAGE-APPLICATIF-AVEC-KUB.md) précisés : seules les URL absolues dépendent encore des en-têtes `X-Forwarded-*`.

## [2026-12-05] ingest | Migration de server.forward-headers-strategy (dépréciée en Spring Boot 4.2)

- `server.forward-headers-strategy` (dépréciée, suppression prévue en 4.4) remplacée par `server.request.header.forwarded.strategy: framework`, centralisée dans `application.yml` (retirée de `application-ephemere.yml` et `application-stagingkub.yml`).
- `server.request.header.forwarded.naming: x-forwarded` explicité : Spring ignore l'en-tête `Forwarded` (RFC 7239), en plus de sa suppression par nginx et NGF ([DECISIONS.md](DECISIONS.md#pourquoi-des-redirections-relatives-en-303-)). Vérifié par un test MockMvc temporaire : un `Forwarded: host=evil.example` seul n'influence plus le `redirect_uri` OAuth2.
- Javadoc de `KeycloakLogoutSuccessHandler` et [PARAMETRAGE-APPLICATIF-AVEC-KUB.md](PARAMETRAGE-APPLICATIF-AVEC-KUB.md) alignés.

## [2026-12-12] ingest | Plugins Jenkins mis à jour par Renovate (catalogue du cœur)

- `plugins.txt` devient la source des versions des plugins Jenkins, qui ne se mettent plus à jour dans l'interface. Raison consignée dans [DECISIONS.md](DECISIONS.md#pourquoi-les-plugins-jenkins-sont-ils-mis-à-jour-par-renovate-et-non-par-linterface-).
- `renovate.json` : manager `jenkins` réactivé, une seule PR, source de données `custom.jenkins-lts` (catalogue de l'update center propre au cœur de `Dockerfile.jenkins`), définie par `Jenkinsfile-Renovate`. Le filtre `constraintsFiltering` de Renovate écarte toutes les versions des plugins Jenkins (contrainte `>=X` incompatible avec la versioning Maven) : non utilisé.
- `Jenkinsfile-Renovate` : vérification du catalogue avant le scan, chemin de validation 5 (résolution de `plugins.txt` par `jenkins-plugin-cli` dans l'image Jenkins, attente si seule une dépendance est trop récente), mail « redémarrage de Jenkins requis ». [RENOVATE_AUTOMERGE_CI.md](RENOVATE_AUTOMERGE_CI.md#5-plugins-et-image-du-controller-jenkins) complété.
- `start-jenkins.sh` : réinstallation complète des plugins quand `plugins.txt` a changé, répertoire `plugins/` vidé Jenkins arrêté. L'image officielle a remplacé `apache-httpcomponents-client-5-api` 5.6.5-212 par sa 5.6-193, jugée plus récente. Procédure dans [infra/jenkins-docker/README.md](../infra/jenkins-docker/README.md#mettre-à-jour-les-plugins).

## [2026-12-12] ingest | Plugins Jenkins : changement de branche et retrait de generate-pluginslist.sh

- `start-jenkins.sh` demande confirmation avant de réinstaller les plugins si la copie de travail n'est pas sur la branche des jobs (`jenkins-casc.yaml`) ; le mail de redémarrage de `Jenkinsfile-Renovate` indique la branche. Note ajoutée à l'étape 5 de [GIT-PROCEDURE-RELEASE.md](GIT-PROCEDURE-RELEASE.md) ; `release.sh` inchangé, il met déjà à jour `BASE_BRANCH` et `baseBranchPatterns`.
- `generate-pluginslist.sh` supprimé : il recopiait dans `plugins.txt` les versions installées par l'interface, sens inverse de la nouvelle source des versions. Mise à jour urgente : modifier `plugins.txt` à la main ([infra/jenkins-docker/README.md](../infra/jenkins-docker/README.md#mettre-à-jour-les-plugins)).

## [2026-12-12] lint | Revérification des docs actifs après les changements de sources

- `docs-lint.py` : 0 erreur, 26 docs signalés « source modifiée après `verifie_le` ». Pour chacun, commits des sources examinés depuis `verifie_le` : les montées de version des bots ne laissent aucune version périmée dans les docs.
- Corrigés : [CSRF_GUIDE.md](CSRF_GUIDE.md) et [SECURITE_WEB_CSP.md](SECURITE_WEB_CSP.md) (`/who` retiré des exclusions CSRF depuis la 1.1.6, dépôt de jeton construit par `CspPolicyBuilder.createCsrfTokenRepository()`) ; [TESTS_INTEGRATION_SANS_KEYCLOAK.md](TESTS_INTEGRATION_SANS_KEYCLOAK.md) réécrit (`TestSecurityConfig` garde le CSRF et les règles de production, `application-test.yml`, client OAuth2 factice, `TestDataLoader`) ; [IMAGE_VERSIONS_MANAGEMENT.md](IMAGE_VERSIONS_MANAGEMENT.md) (`renovate/renovate` épinglée par digest, renvoi pour les plugins) ; [INVENTAIRE_COMPOSANTS_OPEN_SOURCE.md](INVENTAIRE_COMPOSANTS_OPEN_SOURCE.md) (110 entrées dans `plugins.txt`).
- `verifie_le` mis à jour pour ces 5 docs et 19 docs encore exacts au regard des changements de leurs sources (vérification limitée à ces changements, pas une relecture complète).
- Reste ouvert : l'écart `/who`, antérieur aux dernières vérifications, montre que des docs vérifiés peuvent contenir des écarts plus anciens que leur `verifie_le`.

