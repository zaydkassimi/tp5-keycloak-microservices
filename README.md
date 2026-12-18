# Activité Pratique N° 5 - Sécurité des systèmes distribués

OAuth2, OpenID Connect, Keycloak.
Architectures Micro Services - EMSI - Mohamed Youssfi.
Réalisé par Zayd Kassimi, package `net.zayd`.

## Partie 1 : Keycloak 19 et tests Postman

1. Télécharger Keycloak 19, puis le démarrer :

```
bin\kc.bat start-dev
```

Keycloak tourne sur http://localhost:8080

2. Créer le compte Admin au premier démarrage, puis ouvrir la console
   d'administration : http://localhost:8080/admin
3. Créer la Realm : `bdcc-realm`
4. Créer les rôles de la Realm : `ADMIN` et `USER`
5. Créer les utilisateurs, leur donner un mot de passe (Temporary = OFF),
   puis affecter les rôles aux utilisateurs :
   - un utilisateur avec le rôle `ADMIN`
   - un utilisateur avec le rôle `USER`
6. Créer le client à sécuriser pour Angular : `ecom-client-ang`
   (OpenID Connect, client public, redirection http://localhost:4200/*,
   origine web http://localhost:4200).
   C'est ce client qui est utilisé dans `ecom-app-angular`.
7. Pour les tests Postman avec Client ID et Client Secret, créer aussi un
   client confidentiel, activer Direct Access Grants et Service Accounts,
   puis récupérer son Client Secret dans l'onglet Credentials.

### Tests avec Postman

URL du token :
`POST http://localhost:8080/realms/bdcc-realm/protocol/openid-connect/token`
Body : `x-www-form-urlencoded`

Test 1, authentification avec le mot de passe :

```
grant_type=password
client_id=<client confidentiel>
client_secret=<son secret>
username=<utilisateur>
password=<mot de passe>
```

Résultat : un Access Token JWT et un Refresh Token. Le token se décode sur
jwt.io, on y voit `preferred_username` et les rôles dans `realm_access.roles`.

Test 2, authentification avec le Refresh Token :

```
grant_type=refresh_token
client_id=<client confidentiel>
client_secret=<son secret>
refresh_token=<refresh token du test 1>
```

Résultat : un nouvel Access Token, sans redonner le mot de passe.

Test 3, authentification avec Client ID et Client Secret :

```
grant_type=client_credentials
client_id=<client confidentiel>
client_secret=<son secret>
```

Résultat : un Access Token de la machine, sans utilisateur.

## Partie 2 : sécuriser l'architecture micro-services avec Keycloak

Architecture sécurisée avec OAuth2 et OIDC, comme dans les vidéos du prof
(Spring Angular OAuth2 OIDC Keycloak, parties 1 et 2) :

| Service | Port | Rôle |
|---|---|---|
| Keycloak | 8080 | Serveur d'autorisation OAuth2 / OIDC, realm `bdcc-realm` |
| inventory-service | 8087 | Produits, base H2 `products-db`, resource server JWT |
| order-service | 8088 | Commandes, base H2 `orders-db`, OpenFeign vers inventory-service, resource server JWT |
| ecom-app-angular | 4200 | Front Angular 17, keycloak-angular, client `ecom-client-ang` |

Sécurité côté Spring Boot, dans chaque service :

- dépendance `spring-boot-starter-oauth2-resource-server`
- `spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:8080/realms/bdcc-realm`
- `spring.security.oauth2.resourceserver.jwt.jwk-set-uri=http://localhost:8080/realms/bdcc-realm/protocol/openid-connect/certs`
- classe `SecurityConfig` : session STATELESS, CSRF désactivé, CORS ouvert,
  `/h2-console/**` en permitAll, toute autre requête authentifiée,
  JWT validé par le resource server
- classe `JwtAuthConverter` : lit les rôles du token Keycloak
  (`realm_access.roles`) et les transforme en authorities Spring Security,
  pour pouvoir utiliser `@PreAuthorize("hasAuthority('ADMIN')")` ou
  `@PreAuthorize("hasAuthority('USER')")`
- order-service : `FeignInterceptor` ajoute le token JWT de la requête dans
  les appels OpenFeign vers inventory-service, le token suit donc d'un
  service à l'autre

Sécurité côté Angular :

- librairies `keycloak-angular` et `keycloak-js`
- `app.module.ts` : initialisation de Keycloak au démarrage
  (url http://localhost:8080, realm `bdcc-realm`, clientId `ecom-client-ang`)
- `AuthGuard` : protège les routes, redirige vers la page de login Keycloak
  si l'utilisateur n'est pas connecté, et vérifie les rôles demandés
- routes protégées : `products` pour le rôle `ADMIN`,
  `customers`, `orders` et `order-details/:id` pour le rôle `USER`
- `app.component.ts` : affiche le profil de l'utilisateur connecté,
  boutons login et logout

## Lancement, dans cet ordre

1. Keycloak sur le port 8080, avec la realm `bdcc-realm`, les rôles
   `ADMIN` et `USER`, les utilisateurs et le client `ecom-client-ang`
   (Partie 1).
2. `inventory-service` : lancer `InventoryServiceApplication` (port 8087).
3. `order-service` : lancer `OrderServiceApplication` (port 8088).
4. `ecom-app-angular` :

```
cd ecom-app-angular
npm install
ng serve
```

Puis ouvrir http://localhost:4200, se connecter avec un utilisateur
Keycloak, et tester les pages selon son rôle.

Test rapide sans token : appeler http://localhost:8087/api/products sans
Authorization donne 401. Avec un Access Token valide en
`Authorization: Bearer <token>`, la liste des produits répond.
