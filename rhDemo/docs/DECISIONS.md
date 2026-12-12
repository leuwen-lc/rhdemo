---
statut: actif
verifie_le: 2026-12-05
sources:
  - rhDemo/src/main/java/fr/leuwen/rhdemoAPI/springconfig/SecurityConfig.java
  - rhDemo/pom.xml
  - rhDemo/src/main/resources/application.yml
  - rhDemo/infra/stagingkub/kind-config.yaml
  - rhDemo/infra/stagingkub/rbac/
  - rhDemo/infra/stagingkub/networkpolicies/
---

# Décisions techniques

Raisons des choix structurants du projet. Contexte : preuve de concept DevSecOps, logiciel libre à 100 %, indépendance vis-à-vis des plateformes SaaS, fonctionnement sur un seul PC Linux de 16 Go.

Pour le détail de mise en œuvre, suivre les liens vers les documents thématiques.

## Pourquoi BFF (Backend For Frontend) ?

- **Sécurité** : les tokens OAuth2 ne transitent jamais côté client
- **Session stateful** : cookie `JSESSIONID` avec protection CSRF ([CSRF_GUIDE.md](CSRF_GUIDE.md))
- **Simplicité frontend** : pas de gestion de rafraîchissement de token côté Vue.js

## Pourquoi Keycloak ?

- IAM standard de l'industrie, open source
- SSO inter-applications
- Politiques de mots de passe, MFA, vérification email
- Intégration OIDC native avec Spring Security

## Pourquoi 2 environnements de déploiement ?

- **ephemere** : tests rapides en CI, débogage facile
- **stagingkub** : validation Kubernetes, proche d'une production
- Démontre la portabilité de l'application

## Pourquoi OpenBao pour les secrets (et plus SOPS) ?

Le projet a démarré avec SOPS : secrets chiffrés versionnés dans Git, sans infrastructure à faire tourner ([SOPS_SETUP.md](etudes/SOPS_SETUP.md), historique). Mais SOPS laisse dans l'historique Git public des fichiers que la clé AGE, si elle fuit, déchiffre en entier, et ne trace aucune lecture. OpenBao (fork libre de Vault) garde les secrets internes hors de Git, journalise chaque lecture, signe les images sans clé extractible (Transit) et sert les secrets de stagingkub par External Secrets Operator. Il tourne dans `jenkins-docker`, hors du cluster souvent recréé. Son coût : un déverrouillage manuel après chaque redémarrage (clé dans KeePassXC, aucune automatisation sans affaiblir la protection). Les mots de passe PostgreSQL sont renouvelés par `rotate-secrets.py` plutôt que par le moteur database, pour ne pas exposer les bases hors du cluster. Ephemere, jetable, n'a pas besoin de coffre : ses secrets sont tirés au hasard à chaque build. SOPS est abandonné depuis la migration. Étude : [ETUDE_OPENBAO.md](etudes/ETUDE_OPENBAO.md) ; exploitation : [OPENBAO.md](OPENBAO.md).

## Pourquoi Maven pour le frontend ?

- Build unique backend + frontend
- Simplifie la CI/CD (une seule commande `mvnw clean package`)
- Frontend copié dans `target/classes/static/` automatiquement
- L'image Docker finale contient l'application complète

## Pourquoi KinD plutôt que Minikube/K3s ?

- Kubernetes-in-Docker : isolation, reproductibilité
- Clusters éphémères faciles à créer/détruire
- Compatible CI/CD (Docker-in-Docker)
- Représentatif d'un vrai cluster Kubernetes
- **extraMounts** pour la persistance des données hors du conteneur ([kind-config.yaml](../infra/stagingkub/kind-config.yaml))

## Pourquoi StatefulSets + CronJobs pour PostgreSQL ?

- **Simplicité** : pas de dépendance à un opérateur externe
- **Ressources limitées** : adapté à un PC de 16 Go
- **Backups automatiques** : CronJobs quotidiens, rétention configurable (7 jours) ([POSTGRESQL_BACKUP_CRONJOBS.md](POSTGRESQL_BACKUP_CRONJOBS.md))
- **Persistance garantie** : les extraMounts KinD survivent aux redémarrages
- **Contrôle total** : configuration PostgreSQL directe, sans abstraction
- **Débogage facile** : `kubectl logs/exec` standards, pas de CRDs

## Pourquoi RBAC pour Jenkins ?

- **Moindre privilège** : le compte de déploiement (`jenkins-deployer`) n'agit que sur le namespace de l'application ; les montées des composants système passent par un compte distinct, `jenkins-infra-upgrader`, aux droits listés dans [rbac/README.md](../infra/stagingkub/rbac/README.md)
- **Pas d'accès admin** : impossible de générer un kubeconfig admin (CLI `kind` retirée de l'image)
- **Isolation** : aucun accès à `kube-system` ou aux autres namespaces sensibles
- **Audit** : actions traçables via l'API audit Kubernetes
- **Credential sécurisé** : le kubeconfig RBAC est un credential Jenkins chiffré

Détail : [SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md](SECURITE_JENKINS_SERVICEACCOUNT_RBAC.md).

## Pourquoi Network Policies Zero Trust ?

- **Default Deny** : tout trafic est bloqué par défaut, seuls les flux explicites sont autorisés
- **Isolation des données** : les deux PostgreSQL ne communiquent pas entre eux
- **Pas d'exfiltration** : egress vers Internet bloqué (sauf DNS interne)
- **Défense en profondeur** : une application compromise ne se propage pas
- **Conformité** : prépare le terrain pour des audits de sécurité (PCI-DSS, SOC2)

Flux autorisés : [SECURITE_NETWORK_POLICY.md](SECURITE_NETWORK_POLICY.md).

## Pourquoi le merge Renovate est piloté par Jenkins ?

Jenkins n'est pas exposé sur Internet : Forgejo ne peut pas déclencher de webhook entrant et les statuts CI ne remontent jamais vers Forgejo. Le merge se fait donc via l'API Forgejo depuis le pipeline, pas par l'automerge natif de Renovate. Détail : [RENOVATE_AUTOMERGE_CI.md](RENOVATE_AUTOMERGE_CI.md).

## Pourquoi la CI ne scanne-t-elle que les images de l'application ?

Le scan Trivy de `Jenkinsfile-CI` couvre l'application et ce qui est livré avec elle (images d'ephemere et du chart `rhdemo`), pas les composants système de stagingkub (Cilium, NGF, observabilité). Ces composants ne sont pas livrés par la CI : un CVE dans l'un d'eux bloquerait un commit applicatif sans rapport, et recopier leurs images dans `Jenkinsfile-CI` crée un écart avec ce qui est déployé (cas constaté : NGF scanné en 2.6.7, déployé en 2.6.0). Leurs images sont scannées par `Jenkinsfile-Renovate` à chaque montée de chart, à partir du rendu `helm template`. Un CVE publié après un déploiement n'est pas encore détecté : un scan périodique des images du cluster reste à mettre en place. Détail : [TRIVY_SECURITY_SCAN.md](TRIVY_SECURITY_SCAN.md#périmètre-du-scan).

## Pourquoi un délai avant d'installer une image, et pourquoi deux délais ?

Une version ou une image compromise est en général repérée dans les jours qui suivent sa publication : attendre avant de l'installer laisse ce temps. Les nouvelles versions attendent 7 jours (`minimumReleaseAge` de Renovate), ce qui suppose une date de publication : les images sont donc prises sur Docker Hub, interrogé avec un compte en lecture seule, plutôt que sur Quay ou ghcr, qui n'en fournissent pas. Renovate ne retarde jamais une republication de tag (nouveau digest) : `Jenkinsfile-Renovate` impose 48 h depuis la publication, et non 7 jours, car certaines images sont republiées plusieurs fois par semaine et ne seraient jamais installées. Un premier essai comptait le délai depuis la première observation de la PR, avec un état stocké dans des commentaires : plus complexe, et il relançait le délai à chaque nouveau digest. Détail : [RENOVATE_AUTOMERGE_CI.md](RENOVATE_AUTOMERGE_CI.md#délai-des-images-docker).

## Pourquoi les plugins Jenkins sont-ils mis à jour par Renovate et non par l'interface ?

Mis à jour dans l'interface, les plugins s'écartaient de `plugins.txt` sans que rien ne le signale : 45 versions d'écart en décembre 2026, et une réinstallation (`--clean-plugins`, machine vide) serait revenue à des versions vulnérables. `plugins.txt` devient la source des versions : Renovate le met à jour avec le même délai de 7 jours et la même traçabilité que les autres dépendances, et `Jenkinsfile-Renovate` vérifie la résolution des plugins avant de merger. Le redémarrage reste manuel, car Jenkins ne doit pas pouvoir se reconstruire lui-même. Les versions viennent du catalogue de l'update center propre au cœur de l'image, et non du datasource natif de Renovate, qui propose des versions exigeant un cœur plus récent : dans une PR groupée, une seule bloquerait toutes les autres. Une PR par plugin évitait ce blocage, mais multipliait les PR, certaines en attente pendant des mois, et les redémarrages. Détail : [RENOVATE_AUTOMERGE_CI.md](RENOVATE_AUTOMERGE_CI.md#5-plugins-et-image-du-controller-jenkins).

## Pourquoi Swagger UI est-il réservé au profil Maven `dev` ?

Swagger UI ne sert qu'au développement : il était déjà désactivé par configuration en ephemere et stagingkub, mais springdoc restait dans le jar et dans les images, avec le DOMPurify embarqué par swagger-ui. Ses CVE bloquaient la CI (CVE-2026-144292, CVSS 10, build #1157) sans que `fixcve-auto` puisse les accepter seul : une désactivation par propriété Spring est un jugement contextuel, pas une preuve d'inexposition. springdoc n'est donc ajouté que par le profil Maven `dev` (`./mvnw -Pdev spring-boot:run`) : il n'est plus livré, ce qui réduit la surface d'attaque et retire ses dépendances de l'analyse Dependency-Check de la CI. Détail : [infra/dev/README.md](../infra/dev/README.md).

## Pourquoi des redirections relatives en 303 ?

Derrière nginx ou le Gateway, une redirection absolue oblige l'application à reconstruire son URL publique à partir des en-têtes `X-Forwarded-*` : un en-tête manquant produit un `Location` en `http://`, avec un mauvais port ou vers un nom interne ; un `X-Forwarded-Host` injecté redirige vers un domaine tiers (redirection ouverte, empoisonnement de cache). Avec `server.tomcat.servlet.use-relative-redirects: true` (défaut de Spring Boot 4.2, explicité dans `application.yml`), le `ForwardedHeaderFilter` renvoie un `Location` relatif que le navigateur résout à partir de l'URL qu'il a appelée. Spring répond alors `303 See Other` au lieu de `302`, sans effet pour un GET ; les healthchecks de `Jenkinsfile-CI` acceptent 303. C'est une défense en profondeur, pas un remplacement : les URL absolues construites côté serveur (`redirect_uri` OAuth2, `post_logout_redirect_uri` de `KeycloakLogoutSuccessHandler`) dépendent toujours de ces en-têtes, dont la fiabilité repose sur le proxy, qui les écrase et supprime l'en-tête `Forwarded` du client (constat F-06 de l'[audit d'avril 2026](etudes/SECURITE_RHDEMO_AUDIT_20260424_REMEDIE.md)). Côté Spring, `server.request.header.forwarded.naming: x-forwarded` (défaut de Spring Boot 4.2, explicité) ne lit que les `X-Forwarded-*` et ignore l'en-tête `Forwarded` : deuxième barrière si le proxy le laissait passer. Les redirections vers une URL déjà absolue (Keycloak) restent absolues.
