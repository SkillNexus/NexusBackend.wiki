# Workflow d'Authentification avec Keycloak - SkillNexus

## 1. Vue d'ensemble de l'intégration

Keycloak est utilisé comme système central d'Identity and Access Management (IAM) dans l'architecture de SkillNexus. Il gère l'authentification des utilisateurs, tandis que les données de profil complètes sont stockées dans MongoDB.

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│  Client React   │◄───►│   API Gateway   │◄───►│ Microservices   │
│                 │     │                 │     │                 │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│    Keycloak     │◄───►│ MongoDB (Users) │◄───►│    Services     │
│                 │     │                 │     │    Métier       │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## 2. Processus d'inscription d'un utilisateur

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│          │     │          │     │          │     │          │     │          │
│ Frontend │────►│Keycloak  │────►│ Service  │────►│ MongoDB  │────►│ Frontend │
│          │     │Register  │     │ Users    │     │          │     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘     └──────────┘
    │                 │                │                │                │
    │  1. Formulaire  │                │                │                │
    │    inscription  │                │                │                │
    │────────────────►│                │                │                │
    │                 │                │                │                │
    │                 │  2. Création   │                │                │
    │                 │     compte     │                │                │
    │                 │────────────────►                │                │
    │                 │                │                │                │
    │                 │                │  3. Stockage   │                │
    │                 │                │     profil     │                │
    │                 │                │────────────────►                │
    │                 │                │                │                │
    │                 │                │                │  4. Confirm.   │
    │                 │                │                │     création   │
    │                 │                │                │────────────────►
    │                 │                │                │                │
```

### Étapes détaillées:

1. **Saisie des informations d'inscription**
   - L'utilisateur remplit le formulaire d'inscription dans l'interface React
   - Données minimales: email, mot de passe, nom d'utilisateur
   - Le frontend valide le format des données

2. **Création du compte Keycloak**
   - La requête est envoyée à l'API d'inscription Keycloak
   - Keycloak valide les données et crée un compte utilisateur
   - Génération d'un ID utilisateur unique
   - Stockage sécurisé du mot de passe (hashé)
   - Attribution des rôles par défaut (ex: ROLE_USER)

3. **Événement de création et propagation**
   - Keycloak émet un événement "user-created"
   - Le service utilisateur intercepte cet événement
   - Création d'un document utilisateur dans MongoDB avec:
     - Référence à l'ID Keycloak
     - Données de profil initiales
     - Champs vides pour compétences/intérêts

4. **Confirmation et redirection**
   - Retour d'une confirmation de création au frontend
   - Redirection vers la page de complétion du profil
   - Email de vérification envoyé (optionnel pour le MVP)

## 3. Processus de connexion utilisateur

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│          │     │          │     │          │     │          │
│ Frontend │────►│ Keycloak │────►│ Keycloak │────►│ Frontend │
│          │     │  Login   │     │  Tokens  │     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
    │                 │                │                │
    │  1. Identifiants│                │                │
    │────────────────►│                │                │
    │                 │                │                │
    │                 │  2. Validation │                │
    │                 │────────────────►                │
    │                 │                │                │
    │                 │                │  3. Tokens JWT │
    │                 │                │    (Access +   │
    │                 │                │     Refresh)   │
    │                 │                │────────────────►
    │                 │                │                │
```

### Étapes détaillées:

1. **Saisie des identifiants**
   - L'utilisateur entre son email/username et mot de passe
   - Le frontend envoie ces informations à l'endpoint de login Keycloak

2. **Validation des identifiants**
   - Keycloak vérifie les identifiants contre sa base de données
   - Vérification des restrictions (compte actif, non verrouillé)
   - En cas d'échec, retourne un message d'erreur approprié

3. **Génération et retour des tokens**
   - Keycloak génère deux types de tokens JWT:
     - **Access Token**: Courte durée (15-30 minutes), utilisé pour les requêtes API
     - **Refresh Token**: Longue durée (24h-30j), utilisé pour obtenir de nouveaux access tokens
   - Tokens retournés au frontend qui les stocke (localStorage/sessionStorage)
   - Les tokens contiennent: identité utilisateur, rôles, permissions, expiration

## 4. Accès aux API protégées

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│          │     │          │     │          │     │          │
│ Frontend │────►│   API    │────►│  Service │────►│ Réponse  │
│          │     │ Gateway  │     │          │     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
    │                 │                │                │
    │  1. Requête avec│                │                │
    │  Access Token   │                │                │
    │────────────────►│                │                │
    │                 │                │                │
    │                 │  2. Vérification                │
    │                 │     Token JWT  │                │
    │                 │                │                │
    │                 │  3. Requête    │                │
    │                 │  authentifiée  │                │
    │                 │────────────────►                │
    │                 │                │                │
    │                 │                │  4. Données    │
    │                 │                │     protégées  │
    │                 │                │────────────────►
    │                 │                │                │
```

### Étapes détaillées:

1. **Envoi de requête avec token**
   - Le frontend inclut l'Access Token dans l'en-tête Authorization
   - Format: `Authorization: Bearer [token JWT]`

2. **Vérification du token par l'API Gateway**
   - L'API Gateway extrait le token de l'en-tête
   - Vérification de la signature du token avec la clé publique de Keycloak
   - Validation de l'expiration et des claims du token
   - Extraction des informations utilisateur et des rôles

3. **Propagation de l'identité**
   - Si le token est valide, l'API Gateway enrichit la requête avec les informations utilisateur
   - Propagation vers le microservice approprié
   - Contrôle d'accès basé sur les rôles (RBAC)

4. **Traitement sécurisé**
   - Le service traite la requête en connaissant l'identité de l'utilisateur
   - Application des règles de sécurité au niveau métier
   - Retour des données protégées uniquement si autorisé

## 5. Synchronisation entre Keycloak et MongoDB

```
┌────────────────┐     ┌────────────────┐     ┌────────────────┐
│                │     │                │     │                │
│    Keycloak    │────►│ Event Listener │────►│    MongoDB     │
│                │     │                │     │                │
└────────────────┘     └────────────────┘     └────────────────┘
        │                      │                      │
        │                      │                      │
        │   1. Événements      │                      │
        │      utilisateur     │                      │
        │──────────────────────►                      │
        │                      │                      │
        │                      │   2. Propagation     │
        │                      │      des changements │
        │                      │──────────────────────►
        │                      │                      │
```

### Scénarios de synchronisation:

1. **Création d'un utilisateur**
   - Keycloak émet un événement `REGISTER`
   - Le listener capture cet événement
   - Création d'un nouveau document utilisateur dans MongoDB

2. **Mise à jour d'informations de base**
   - Keycloak émet un événement `UPDATE_PROFILE`
   - Mise à jour des champs correspondants dans MongoDB:
     - Email, nom, prénom si applicable

3. **Suppression d'un compte**
   - Keycloak émet un événement `DELETE_ACCOUNT`
   - Options possibles:
     - Suppression du document utilisateur dans MongoDB
     - Marquage comme inactif/supprimé (soft delete)

4. **Verrouillage de compte**
   - Keycloak émet un événement `LOCK`
   - Mise à jour du statut utilisateur dans MongoDB

## 6. Architecture détaillée avec Spring Security

```
┌────────────────────────────────────────────┐
│ Client React                               │
│                                            │
│  ┌────────────────┐    ┌────────────────┐  │
│  │ Keycloak JS    │    │ Local Storage  │  │
│  │ Adapter        │    │ (Tokens)       │  │
│  └────────────────┘    └────────────────┘  │
└────────────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────┐
│ API Gateway (Spring Cloud Gateway)         │
│                                            │
│  ┌────────────────┐    ┌────────────────┐  │
│  │ Spring Security│    │ Token Verifier │  │
│  │ Keycloak       │    │                │  │
│  └────────────────┘    └────────────────┘  │
└────────────────────────────────────────────┘
                │
                ▼
┌────────────────────────────────────────────┐
│ Microservices (Spring Boot)                │
│                                            │
│  ┌────────────────┐    ┌────────────────┐  │
│  │ Spring Security│    │ Method Security│  │
│  │ Config         │    │ Annotations    │  │
│  └────────────────┘    └────────────────┘  │
└────────────────────────────────────────────┘
```

### Configuration Spring Security (exemple)

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends KeycloakWebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        super.configure(http);
        http
            .authorizeRequests()
            .antMatchers("/api/public/**").permitAll()
            .antMatchers("/api/users/**").hasRole("USER")
            .antMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated();
    }
    
    @Bean
    public KeycloakConfigResolver keycloakConfigResolver() {
        return new KeycloakSpringBootConfigResolver();
    }
    
    @Override
    protected SessionAuthenticationStrategy sessionAuthenticationStrategy() {
        return new RegisterSessionAuthenticationStrategy(
            new SessionRegistryImpl());
    }
}
```

## 7. Flux de rafraîchissement des tokens

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│          │     │          │     │          │     │          │
│ Frontend │────►│ Keycloak │────►│ Keycloak │────►│ Frontend │
│          │     │  Token   │     │   New    │     │          │
│          │     │  Refresh │     │  Tokens  │     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
    │                 │                │                │
    │ 1. Refresh Token│                │                │
    │────────────────►│                │                │
    │                 │                │                │
    │                 │  2. Validation │                │
    │                 │────────────────►                │
    │                 │                │                │
    │                 │                │ 3. New Access  │
    │                 │                │    & Refresh   │
    │                 │                │    Tokens      │
    │                 │                │────────────────►
    │                 │                │                │
```

### Étapes du rafraîchissement:

1. **Détection d'expiration**
   - Le frontend détecte que l'Access Token est expiré
   - Utilisation du Refresh Token pour demander un nouvel Access Token

2. **Appel API de rafraîchissement**
   - Envoi du Refresh Token à l'endpoint token de Keycloak
   - Keycloak valide le Refresh Token (signature, expiration)

3. **Émission de nouveaux tokens**
   - Si valide, Keycloak génère un nouvel Access Token
   - Optionnellement, génération d'un nouveau Refresh Token
   - Stockage des nouveaux tokens dans le frontend
   - Reprise des appels API avec le nouvel Access Token

## 8. Bonnes pratiques d'implémentation

### 8.1 Sécurité

- **Sécurisation des communications**: Utiliser HTTPS pour toutes les communications
- **Protection CSRF**: Implémenter une protection contre les attaques CSRF
- **Durée de vie des tokens**: Access Token (15-30 min), Refresh Token (max 30 jours)
- **Révocation de tokens**: Mécanisme de déconnexion forçant la révocation des tokens

### 8.2 Configuration Keycloak

- **Realm**: Créer un realm dédié pour SkillNexus
- **Client**: Configurer un client pour chaque application (frontend, backend)
- **Roles**: Définir une hiérarchie de rôles (USER, ADMIN)
- **Scope**: Limiter les claims inclus dans les tokens au minimum nécessaire

### 8.3 Gestion des utilisateurs

- **Import initial**: Prévoir un mécanisme d'import pour les utilisateurs existants
- **Migration**: Stratégie pour la migration des mots de passe lors de l'adoption
- **Admin UI**: Utilisation de l'interface d'administration Keycloak pour la gestion

### 8.4 Haute disponibilité

- **Cluster Keycloak**: Configuration en cluster pour la haute disponibilité
- **Cache distribué**: Utilisation d'Infinispan pour le cache distribué
- **Base de données dédiée**: Base PostgreSQL dédiée pour Keycloak