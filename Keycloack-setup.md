# Étape 1 : Installation
1 . Allez sur [keycloak docker image](https://www.keycloak.org/getting-started/getting-started-docker)
2 . Copier l'url de l'image et changer le port local ( gauche) pour 8181 ou autre non utilisé ( laisser celui de droite sur 8080)
<img width="996" alt="Capture d’écran 2025-05-10 à 14 53 44" src="https://github.com/user-attachments/assets/9888b7ec-a4b6-42e9-a0e7-bd2f63ed66db" />

3 . Copier l'url ( docker run -p 8181:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:26.2.4 start-dev. ) dans le terminal (console) et appuyer sur entrer.
Vérifier que l'image keycloack tourne bien sur docker desktop
<img width="1314" alt="Capture d’écran 2025-05-10 à 14 55 42" src="https://github.com/user-attachments/assets/eb33a56c-d587-4f7f-9dfd-d9696025c575" />

4 . Dans le navigateur, entrer "localhost:8181" ( le port choisi lors de l'installation de l'image) vous devriez voir un formulaire keycloack de login, entrer "admin" dans username et "admin" dans password.
<img width="1290" alt="Capture d’écran 2025-05-10 à 14 58 31" src="https://github.com/user-attachments/assets/d11488f9-3708-44f2-abd2-e342bd31a663" />

Vous êtes maintenant connecté dans le dashboard keycloack
<img width="1351" alt="Capture d’écran 2025-05-10 à 14 58 54" src="https://github.com/user-attachments/assets/9293d571-f7d0-48db-a639-b67a5226ef6a" />





## Étape 2 : Configuration
## **Intro**:
On veut connecter notre application microservice à notre application comme service d'authentification et autorisation.

Pour se faire :

1 . Créer un nouveau "Realm" ( il s'agit d'un client au service Keycloack, en gros notre application) 
<img width="1122" alt="Capture d’écran 2025-05-10 à 15 02 13" src="https://github.com/user-attachments/assets/fbef11f3-3d01-4d63-8a45-c7931ddeb027" />
Appuyer sur "Create realm" 
(Important : il ne faut jamais utiliser le realm "master" pour configurer à une de nos applications car celui-ci doit être laisser neutre)

2 . Choisissez un nom pour votre realm ( logiquement celui de votre application avec -realm)
<img width="1141" alt="Capture d’écran 2025-05-10 à 15 03 47" src="https://github.com/user-attachments/assets/8ebb4123-0af6-4688-a339-d706a41ffadb" />
Une fois créer vous devriez voir le nom de votre realm en haut à gauche du dashboard avec la mention "current-realm"

3 . Maintenant nous voulons créer un client ( Les clients sont des applications et des services qui peuvent demander l’authentification d’un utilisateur.). 
- Cliquez sur "Client" dans la side bar et cliquer sur "Create client"
- ajouter un nom dans le champ "Client ID" et laisser le reste vide
<img width="1329" alt="Capture d’écran 2025-05-10 à 15 09 35" src="https://github.com/user-attachments/assets/ef4ef023-eb46-47f1-9dbf-2f31873f325e" />

- appuyer sur next et cocher les cases comme sur l'image
<img width="1043" alt="Capture d’écran 2025-05-10 à 15 10 17" src="https://github.com/user-attachments/assets/a0919e0a-1c0c-4677-8d45-d67c4d6f230a" />
- appuyer sur next et faite comme sur l'image ( le port de redirection ici est celui de mon frontend, adaptez le celon votre besoin et votre configuration)
<img width="1055" alt="Capture d’écran 2025-05-10 à 15 11 39" src="https://github.com/user-attachments/assets/45a72112-3f92-42de-94ce-256581239674" />

4 . Maintenant que vous avez créer le client dans la page de ce client cliquez sur advance descendez dans la section jusqu'a voir "Proof Key for Code Exchange Code Challenge Method " selectionné "[265](https://github.com/SkillNexus/NexusBackend/wiki/PCKE-%E2%80%90-256-avec-Keycloack)" 
<img width="1255" alt="Capture d’écran 2025-05-10 à 15 18 18" src="https://github.com/user-attachments/assets/7f0d3d82-d847-4eee-a738-5fddb0531458" />

IMPORTANT : appuyer sur "Save" dans la section
Votre client est créé ! 

## Étape 3 : Implémentation dans l'application
### **Intro** : 

Nous voulons que lorsqu'un client n'est pas authentifier dans keycloack qu'il n'est pas tous les accés. Si vous retester de faire vos requetes sur Postman depuis le port de votre Service API-GATEWAY vous devriez voir "401 Unauthorized" car Keycloack n'a pas authentifier ce service ( la sécurité fonctionne). 
Je vais maintenant vous guider étape par étape pour configurer keycloack dans votre application: 

### 1 . Aller dans votre API-GATEWAY et aller dans l'application.yml
 - rentrer le champs comme sur l'image ( **attention** celui doit être en dessous du champs **spring** et non sous un champ comme eureka)
<img width="830" alt="Capture d’écran 2025-05-10 à 15 25 33" src="https://github.com/user-attachments/assets/d1172b13-0b61-4d90-acb0-543f08c709d3" />

_L'uri que vous voyez est l'uri de connexion à notre "**realm**" keycloack, voici comment le recupérer : _

- Allez dans votre dashboard keycloack et cliquer sur "Realm setting" (présent dans la side-bar) 
- scroller en bas et cliquer sur l'url "OpenID Endpoint Configuration"
- celle-ci ouvrira des lignes en format JSON ( ci celles-ci ne sont pas formater (lisible) allez sur le site [jwt.io](https://jwt.io/) et collez le texte)
- copier l'url dans le champ "jwks_uri" 
<img width="951" alt="Capture d’écran 2025-05-10 à 15 32 49" src="https://github.com/user-attachments/assets/e7a10eb6-a14d-453c-8142-1451966d9e0d" />
- retourner dans votre application.yml et collez l'uri

### 2 . Configuration de la sécurité dans API-GATEWAY

 - Créer une class SecurityConfig 
 - Copiez le code
`import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.reactive.EnableWebFluxSecurity;
import org.springframework.security.config.web.server.ServerHttpSecurity;
import org.springframework.security.web.server.SecurityWebFilterChain;


@Configuration
@EnableWebFluxSecurity
public class SecurityConfig {

    @Bean
    public SecurityWebFilterChain securityWebFilterChain(ServerHttpSecurity http) {
        return http
                .csrf(ServerHttpSecurity.CsrfSpec::disable)
                    .authorizeExchange(exchange -> exchange
                        .pathMatchers("actuator/*").permitAll()
                        .anyExchange().authenticated()
                    )
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
                .build();
    }
`
IMPORTANT : veillez à avoir les dépendances suivantes dans votre POM.XML :
` <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-gateway</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
        </dependency>
`

- tester vos requetes depuis le port de votre api-gateway dans Postman vous devriez désormais voir **"401 Unauthorized"** cela veut dire que keycloack est bien relié à votre api-gateway ( **rappel**: on configure keycloack à l'api-gateway car il est le pont entre votre client (frontend) et votre serveur).

## 3 . Faire fonctionner l'authentification 

 - Dans Postman dans votre url de requete ( **celle pour créer** (register) un user) allez dans la page "Authorization et selectionner "OAuth 2.0

- Descendez jusqu'a "Configure New Token" 
- Donnez un nom à votre token (par exemple: *nom de l'app*- app-token
- Dans le champ "Grant type" slectionner "Authorization Code (with PCKE)
- Dans le champs "Callback URL" mettez l'url de callback du client que vous avez crée dans keycloack (la mienne est :http://localhost:5173)
(image de postman)
<img width="604" alt="Capture d’écran 2025-05-10 à 15 47 00" src="https://github.com/user-attachments/assets/1d5f9f9d-ab4e-4288-b0e5-92259c03e9d6" />

- Dans le champ **"Auth URL"** retourner dans votre jwt.IO avec toutes les lignes JSON et selectionner l'uri dans le champ "authorization-endpoint"
<img width="937" alt="Capture d’écran 2025-05-10 à 15 48 23" src="https://github.com/user-attachments/assets/e9e40b0c-7a21-4c9a-afb4-78ca5c518611" />

- Dans le champs **"Access Token URL"** faite de même que pour le champ "Auth URL" et selectionner l'uri dans la ligne en dessous "token_endpoint"
<img width="880" alt="Capture d’écran 2025-05-10 à 15 50 05" src="https://github.com/user-attachments/assets/49b30d96-16f3-4e82-af0d-b72e6aba5ac5" />
- Collez chacunes de ces uri dans leur champ

- Dans le champ "Client ID" coller clientID que vous avez créer dans la première partie
- enfin dans le champs "Code Challenge Method" selectionner **"S265"** 
IMPORTANT: veillez à ce que le champ "scope" soit vide

- Cliquez sur "Get new access token" tout en bas
<img width="600" alt="Capture d’écran 2025-05-10 à 15 53 24" src="https://github.com/user-attachments/assets/3fbd79f3-8bc8-47b7-8c33-7c80229e3b3e" />
(Cela vous ouvrira une popup keycloak de formulaire de login.)

- retourner dans votre dashboard keycloack et dans la side-bar cliquez sur "User"
<img width="984" alt="Capture d’écran 2025-05-10 à 15 55 01" src="https://github.com/user-attachments/assets/5be36f95-3dee-4e97-8c10-a8572d28c42e" />
- cliquez sur **"Add user"**
<img width="824" alt="Capture d’écran 2025-05-10 à 15 56 32" src="https://github.com/user-attachments/assets/d959ea13-29a5-4cf9-a389-ad4b5f6b74be" />
- appuyez sur Create 
- Dans la page qui vient de s'ouvrir appuyer sur **"credentials"** (dans la nav-bar de cette page) et appuyez sur **"Set Password"** et rentrez un password de votre choix. Avant d'appuyer sur créer  **décochez "Temporary"** cela sera plus simple pour vos test.

- Vous pouvez désormais rentrer votre username et le password et vous êtes maintenant authentifié par keycloak

Dans la section "Authorization" dans Postman en remontant en haut vous verrez que votre token à était générez. 
Vous pouvez maintenant l'utilser pour toutes les autres requetes de votre api-gateway.

----------------------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------------------
# Comment tester la création d'un user dans keycloack

**Intro **: On a pu s'authentifier après avoir injecté un user depuis l'adin Keycloak mais on aimerai pouvoir créer un user via un formulaire.


## Étape 1 : Configuration

- Dans votre dashboard admin keycloak, allez dans "Realm Settings" dans la nav-bar aller dans "Login" et coché "User registration"
<img width="914" alt="Capture d’écran 2025-05-14 à 00 26 11" src="https://github.com/user-attachments/assets/4801e35a-825f-4309-b837-d81125d05530" />


- Votre configuration est déjà terminé !! Place aux tests


## Étape 2 : Test

- Pour ce faire rentrer l'url : http://localhost:8181/realms/<le nom de votre realms> :
<img width="1630" alt="Capture d’écran 2025-05-14 à 00 21 35" src="https://github.com/user-attachments/assets/f0d2fc8f-53fb-4d25-b80c-2cc31a3813fb" />

- Puis rentrer ce lien : 

<img width="582" alt="Capture d’écran 2025-05-14 à 00 22 15" src="https://github.com/user-attachments/assets/bed1b540-2615-4465-99ac-3d03a79733f0" />



- Vous devriez voir ce formulaire 


<img width="1056" alt="Capture d’écran 2025-05-14 à 00 22 51" src="https://github.com/user-attachments/assets/ac186162-90f1-4e68-bfb4-0f56e7519907" />

- Cliquer sur register et rentrer les informations dans les champs 

<img width="765" alt="Capture d’écran 2025-05-14 à 00 28 35" src="https://github.com/user-attachments/assets/1e394957-56a1-4b83-9564-3fa7ab5d4989" />


- Une fois crée, vous devriez voir cela : 

<img width="1570" alt="Capture d’écran 2025-05-14 à 00 28 58" src="https://github.com/user-attachments/assets/d86fbf82-0ff8-4386-bad3-1b237cbdf740" />


- Cliquez sur **"Save"** et retourner dans votre dashboard admin et dans la side bar cliquez sur "User" et vérifier si il est bien présent:


<img width="1294" alt="Capture d’écran 2025-05-14 à 00 31 01" src="https://github.com/user-attachments/assets/4f96f1c8-742b-4a07-b57d-943cd701b405" />


- Toto est bien présent et enregistré dans keycloak





