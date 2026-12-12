---
statut: actif
verifie_le: 2026-12-12
sources:
  - rhDemo/src/test/java/fr/leuwen/rhdemoAPI/config/TestSecurityConfig.java
  - rhDemo/src/main/java/fr/leuwen/rhdemoAPI/springconfig/SecurityConfig.java
  - rhDemo/src/test/java/fr/leuwen/rhdemoAPI/config/TestDataLoader.java
  - rhDemo/src/test/resources/application-test.yml
---

# Tests d'intégration sans Keycloak

Les tests d'intégration (`*IT.java`, Failsafe : `./mvnw verify`) démarrent le contexte Spring complet sur une base H2 en mémoire, sans Keycloak ni PostgreSQL. L'authentification est simulée par `@WithMockUser` ; le reste de la sécurité (CSRF, CSP, règles d'accès, `@PreAuthorize`) est celui de la production.

## Profil `test`

| Composant | Production | Profil `test` |
| --- | --- | --- |
| Chaîne de filtres | [`SecurityConfig`](../src/main/java/fr/leuwen/rhdemoAPI/springconfig/SecurityConfig.java) (`@Profile("!test")`) : login OAuth2 Keycloak | [`TestSecurityConfig`](../src/test/java/fr/leuwen/rhdemoAPI/config/TestSecurityConfig.java) (`@Profile("test")`) : authentification basique, utilisateur fourni par `@WithMockUser` |
| Rôles | `GrantedAuthoritiesKeyCloakMapper` (`@Profile("!test")`) extrait les rôles du token | rôles déclarés dans `@WithMockUser(roles = …)`, sans préfixe `ROLE_` |
| Base | PostgreSQL | H2 en mémoire, schéma créé par Hibernate (`ddl-auto: create-drop`) |
| Données | `data.sql` | [`TestDataLoader`](../src/test/java/fr/leuwen/rhdemoAPI/config/TestDataLoader.java) : 4 employés insérés par le repository après la création du schéma |
| Configuration | `application*.yml` | [`application-test.yml`](../src/test/resources/application-test.yml) |

## Ce que `TestSecurityConfig` reprend de la production

`TestSecurityConfig` ne remplace que le mode d'authentification. Le reste est identique à `SecurityConfig`, pour que les tests vérifient la sécurité réellement livrée :

- **CSRF actif**, avec le même dépôt de jeton (`CspPolicyBuilder.createCsrfTokenRepository()`) et les mêmes exclusions (`/error*`, `/api-docs`, `/actuator/**`). Une requête POST, PUT ou DELETE doit porter un jeton : `.with(csrf())` dans MockMvc. Le gestionnaire `TestSpaCsrfTokenRequestHandler` valide le jeton sans masquage XOR, comme `SpaCsrfTokenRequestHandler` en production ([CSRF_GUIDE.md](CSRF_GUIDE.md)).
- **CSP** construite par le même `CspPolicyBuilder` ([SECURITE_WEB_CSP.md](SECURITE_WEB_CSP.md)).
- **Règles d'accès** : `/actuator/health` et `/actuator/prometheus` publics, autres endpoints actuator et `/api-docs/**` réservés au rôle `admin`, `/front` aux rôles `consult` et `MAJ`, le reste authentifié.
- **`@EnableMethodSecurity`** : les `@PreAuthorize` des contrôleurs s'appliquent.

Une évolution des règles de `SecurityConfig` doit donc être reportée dans `TestSecurityConfig`.

## Client OAuth2 factice

`SecurityConfig` désactivé, l'auto-configuration OAuth2 de Spring Boot lit toujours `spring.security.oauth2.client.*`. `application-test.yml` déclare donc un client `keycloak` factice (identifiants et URL de test) : le contexte démarre sans jamais contacter de serveur.

## Écrire un test d'intégration

Annotations utilisées par les tests existants (par exemple [`EmployeControllerIT`](../src/test/java/fr/leuwen/rhdemoAPI/controller/EmployeControllerIT.java)) :

```java
@SpringBootTest
@TestPropertySource(locations = "classpath:application-test.yml")
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Import(TestDataLoader.class)
```

- Authentification : `@WithMockUser(username = "…", roles = {"consult"})` sur la méthode de test, ou `.with(user(…).roles(…))` sur la requête.
- Écriture : ajouter `.with(csrf())`, sinon la requête est refusée en 403.
- Nommage : suffixe `IT` (ou `ITCase`), exécuté par Failsafe et non par Surefire.
