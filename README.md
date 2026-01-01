# 🚗 Architecture Microservices avec RestTemplate

Architecture microservices complète utilisant Spring Boot, Spring Cloud Netflix Eureka pour la découverte de services, Spring Cloud Gateway pour le routage, et RestTemplate pour la communication inter-services.

## 📋 Table des Matières

- [Vue d'ensemble](#-vue-densemble)
- [Architecture](#-architecture)
- [Technologies](#-technologies)
- [Microservices](#-microservices)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Démarrage](#-démarrage)
- [API Endpoints](#-api-endpoints)
- [Démonstration](#-démonstration)

## 🎯 Vue d'ensemble

Ce projet démontre une architecture microservices moderne où :
- Un **Service Registry (Eureka)** gère la découverte et l'enregistrement des services
- Une **API Gateway** route les requêtes vers les microservices appropriés
- Le **Service Voiture** gère les informations des voitures et communique avec le service Client via RestTemplate
- Le **Service Client** gère les informations des clients

### Cas d'usage
L'application permet de gérer une flotte de voitures et leurs propriétaires (clients). Lorsqu'on interroge une voiture, le système récupère automatiquement les informations du client propriétaire via la communication inter-services.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      API Gateway                         │
│                    (Port: 8888)                          │
│           Routes toutes les requêtes externes            │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ▼
         ┌─────────────────┐
         │  Eureka Server  │
         │   (Port: 8761)  │
         │Service Discovery│
         └────────┬────────┘
                  │
      ┌───────────┴───────────┐
      │                       │
      ▼                       ▼
┌─────────────┐         ┌─────────────┐
│   SERVICE   │         │   SERVICE   │
│   CLIENT    │◄────────┤   VOITURE   │
│ (Port 8082) │         │ (Port 8083) │
│             │         │             │
│  MySQL DB   │         │  MySQL DB   │
└─────────────┘         └─────────────┘
                        RestTemplate
```

### Flux de communication

1. **Enregistrement** : Au démarrage, chaque service s'enregistre auprès d'Eureka Server
2. **Découverte** : Le Gateway découvre les services disponibles via Eureka
3. **Routage** : Les requêtes passent par le Gateway qui les route vers le bon service
4. **Communication inter-services** : Le Service Voiture utilise RestTemplate pour récupérer les données client via le Gateway

## 🛠️ Technologies

### Core Framework
- **Spring Boot 3.1.8 / 3.5.8** - Framework principal pour les microservices
- **Java 17** - Version du JDK

### Spring Cloud
- **Spring Cloud Netflix Eureka** - Service Discovery
  - Eureka Server (2025.0.0)
  - Eureka Client (2022.0.5)
- **Spring Cloud Gateway** - API Gateway et routage
- **Spring Cloud Dependencies** - Gestion des dépendances Cloud

### Persistence
- **Spring Data JPA** - Gestion de la persistance
- **MySQL 8.x** - Base de données relationnelle
- **MySQL Connector/J 8.4.0** - Driver JDBC MySQL
- **Hibernate** - ORM avec MySQL8Dialect

### Communication
- **RestTemplate** - Client HTTP pour la communication synchrone entre services
- **Spring Web** - REST API

### Utilitaires
- **Lombok** - Réduction du code boilerplate
- **Spring Boot DevTools** - Outils de développement
- **Spring Boot Actuator** - Monitoring et métriques
- **Spring Boot Starter Test** - Tests unitaires et d'intégration

### Build & Packaging
- **Maven** - Gestion des dépendances et build
- **Spring Boot Maven Plugin** - Packaging des applications

## 🔧 Microservices

### 1. TP-20-Eureka (Service Registry)

**Port** : `8761`

**Rôle** : Serveur de découverte de services permettant aux microservices de s'enregistrer et de se découvrir mutuellement.

**Configuration clé** :
- N'enregistre pas lui-même dans Eureka (`register-with-eureka: false`)
- Ne récupère pas le registre (`fetch-registry: false`)
- Logs Eureka réduits pour plus de clarté

**Dépendances principales** :
- `spring-cloud-starter-netflix-eureka-server`

**Accès** : http://localhost:8761

---

### 2. TP-20-Gateway (API Gateway)

**Port** : `8888`

**Rôle** : Point d'entrée unique pour toutes les requêtes client. Route les requêtes vers les microservices appropriés en utilisant Eureka pour la découverte.

**Configuration clé** :
- Service Discovery activé (`enabled: true`)
- S'enregistre auprès d'Eureka
- Fournit un point d'accès unifié aux services

**Dépendances principales** :
- `spring-cloud-starter-gateway`
- `spring-cloud-starter-netflix-eureka-client`
- `spring-boot-starter-actuator`

**Routes** :
- `/SERVICE-CLIENT/**` → Service Client (port 8082)
- `/SERVICE-CAR/**` → Service Voiture (port 8083)

---

### 3. TP-20-Client (Service Client)

**Port** : `8082`

**Rôle** : Gère les opérations CRUD sur les clients (propriétaires de voitures).

**Entité Client** :
```java
@Entity
public class Client {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nom;    // Nom du client
    private Float age;     // Âge du client
}
```

**Endpoints** :
- `GET /api/client` - Liste tous les clients
- `GET /api/client/{id}` - Récupère un client par ID
- `POST /api/client` - Ajoute un nouveau client

**Configuration Base de données** :
- **URL** : `jdbc:mysql://localhost:3306/clientservicedb`
- **Driver** : MySQL 8
- **Hibernate** : DDL auto = `create-drop`
- **Pool de connexions** : HikariCP (max 5 connexions)

**Dépendances principales** :
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-data-rest`
- `spring-cloud-starter-netflix-eureka-client`
- `mysql-connector-j`
- `lombok`

---

### 4. TP-20-Voiture (Service Voiture)

**Port** : `8083`

**Rôle** : Gère les voitures et communique avec le Service Client via RestTemplate pour enrichir les données des voitures avec les informations des propriétaires.

**Entité Car** :
```java
@Entity
public class Car {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String brand;      // Marque de la voiture
    private String model;      // Modèle de la voiture
    private String matricule;  // Plaque d'immatriculation
    private Long client_id;    // ID du client propriétaire
}
```

**Modèle CarResponse** :
```java
public class CarResponse {
    private Long id;
    private String brand;
    private String model;
    private String matricule;
    private Client client;  // Données complètes du client récupérées via RestTemplate
}
```

**Endpoints** :
- `GET /api/car` - Liste toutes les voitures avec les détails des clients
- `GET /api/car/{id}` - Récupère une voiture par ID avec les détails du client

**Communication inter-services** :
Le service utilise RestTemplate pour appeler le Service Client via le Gateway :
```java
private static final String CLIENT_SERVICE_URL = 
    "http://localhost:8888/SERVICE-CLIENT/api/client/";

Client client = restTemplate.getForObject(
    CLIENT_SERVICE_URL + car.getClient_id(), 
    Client.class
);
```

**Configuration Base de données** :
- **URL** : `jdbc:mysql://localhost:3306/carservicedb?createDatabaseIfNotExist=true`
- **Driver** : MySQL 8
- **Hibernate** : DDL auto = `create-drop`

**Dépendances principales** :
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-data-rest`
- `spring-cloud-starter-netflix-eureka-client`
- `mysql-connector-j`
- `lombok`

## 📦 Prérequis

- **Java 17** ou supérieur
- **Maven 3.6+**
- **MySQL 8.x**
- IDE recommandé : IntelliJ IDEA, Eclipse, ou VSCode

## 📥 Installation

### 1. Cloner le projet

```bash
git clone <repository-url>
cd TP-20-Architecture-Micro-services-avec-RestTemplate
```

### 2. Configurer MySQL

Créer les bases de données nécessaires :

```sql
CREATE DATABASE carservicedb;
CREATE DATABASE clientservicedb;
```

Ou laisser Spring Boot créer automatiquement `carservicedb` grâce à `createDatabaseIfNotExist=true`.

### 3. Vérifier les configurations

Les fichiers de configuration se trouvent dans `src/main/resources/application.yml` de chaque service.

**Paramètres MySQL par défaut** :
- Username : `root`
- Password : `` (vide)
- Host : `localhost:3306`

Modifier si nécessaire dans les fichiers `application.yml`.

## ⚙️ Configuration

### Structure des fichiers de configuration

Chaque microservice possède son fichier `application.yml` :

#### Eureka Server (`TP-20-Eureka/src/main/resources/application.yml`)
```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false
    fetch-registry: false
```

#### API Gateway (`TP-20-Gateway/src/main/resources/application.yml`)
```yaml
server:
  port: 8888

spring:
  application:
    name: Gateway
  cloud:
    discovery:
      enabled: true

eureka:
  instance:
    hostname: localhost
```

#### Service Client (`TP-20-Client/src/main/resources/application.yml`)
```yaml
server:
  port: 8082

spring:
  application:
    name: SERVICE-CLIENT
  datasource:
    url: jdbc:mysql://localhost:3306/clientservicedb
    username: root
    password: 

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

#### Service Voiture (`TP-20-Voiture/src/main/resources/application.yml`)
```yaml
server:
  port: 8083

spring:
  application:
    name: SERVICE-CAR
  datasource:
    url: jdbc:mysql://localhost:3306/carservicedb?createDatabaseIfNotExist=true
    username: root
    password: 

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

## 🚀 Démarrage

### Ordre de démarrage (IMPORTANT)

Les services doivent être démarrés dans cet ordre :

#### 1. Démarrer Eureka Server

```bash
cd TP-20-Eureka
mvn spring-boot:run
```

Vérifier que Eureka est démarré : http://localhost:8761

#### 2. Démarrer le Service Client

```bash
cd TP-20-Client
mvn spring-boot:run
```

#### 3. Démarrer le Service Voiture

```bash
cd TP-20-Voiture
mvn spring-boot:run
```

#### 4. Démarrer l'API Gateway

```bash
cd TP-20-Gateway
mvn spring-boot:run
```

### Compilation de tous les services

Pour compiler tous les services à la fois :

```bash
# À la racine du projet
mvn clean install

# Ou pour chaque service
cd TP-20-Eureka && mvn clean install
cd ../TP-20-Gateway && mvn clean install
cd ../TP-20-Client && mvn clean install
cd ../TP-20-Voiture && mvn clean install
```

### Vérification du démarrage

1. **Eureka Dashboard** : http://localhost:8761
   - Vérifier que `GATEWAY`, `SERVICE-CLIENT`, et `SERVICE-CAR` sont enregistrés

2. **Gateway Actuator** : http://localhost:8888/actuator/health
   - Doit retourner `{"status":"UP"}`

3. **Services via Gateway** :
   - http://localhost:8888/SERVICE-CLIENT/api/client
   - http://localhost:8888/SERVICE-CAR/api/car

## 🔌 API Endpoints

### Via API Gateway (Recommandé)

#### Service Client

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | http://localhost:8888/SERVICE-CLIENT/api/client | Liste tous les clients |
| GET | http://localhost:8888/SERVICE-CLIENT/api/client/{id} | Récupère un client par ID |
| POST | http://localhost:8888/SERVICE-CLIENT/api/client | Crée un nouveau client |

**Exemple de création de client (POST)** :
```json
{
  "nom": "Dupont",
  "age": 35.0
}
```

#### Service Voiture

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | http://localhost:8888/SERVICE-CAR/api/car | Liste toutes les voitures avec détails clients |
| GET | http://localhost:8888/SERVICE-CAR/api/car/{id} | Récupère une voiture par ID avec détails client |

**Réponse exemple** :
```json
{
  "id": 1,
  "brand": "Toyota",
  "model": "Corolla",
  "matricule": "ABC-123",
  "client": {
    "id": 1,
    "nom": "Dupont",
    "age": 35.0
  }
}
```

### Accès direct (Sans Gateway)

#### Service Client
- `GET http://localhost:8082/api/client`
- `GET http://localhost:8082/api/client/{id}`
- `POST http://localhost:8082/api/client`

#### Service Voiture
- `GET http://localhost:8083/api/car`
- `GET http://localhost:8083/api/car/{id}`

## 📸 Démonstration

### Vérification dans Eureka

Tous les services enregistrés dans Eureka :

![Eureka Dashboard](https://github.com/user-attachments/assets/a51085fe-bfa7-44a2-9f21-eb95ab466f2d)

### Récupération des clients via Gateway

`GET http://localhost:8888/SERVICE-CLIENT/api/client`

![Liste des clients](https://github.com/user-attachments/assets/c295be16-ff6b-46c8-83df-729b6f299bbb)

### Récupération des voitures avec détails clients via Gateway

`GET http://localhost:8888/SERVICE-CAR/api/car`

<img width="682" height="972" alt="Liste des voitures" src="https://github.com/user-attachments/assets/23a32abb-4b31-4586-bd6a-fc7d7b8a99da" />

### Récupération d'une voiture spécifique

`GET http://localhost:8083/api/car/1`

![Détails d'une voiture](https://github.com/user-attachments/assets/896bf2dd-780e-424c-a688-0d88b5f82a6e)

## 🧪 Tests

Pour exécuter les tests de chaque service :

```bash
# Service Client
cd TP-20-Client
mvn test

# Service Voiture
cd TP-20-Voiture
mvn test

# Gateway
cd TP-20-Gateway
mvn test

# Eureka
cd TP-20-Eureka
mvn test
```

## 🐛 Résolution des problèmes

### Les services ne s'enregistrent pas dans Eureka

- Vérifier qu'Eureka Server est démarré en premier
- Vérifier l'URL Eureka dans `application.yml` : `http://localhost:8761/eureka/`
- Attendre 30 secondes pour l'enregistrement (délai par défaut)

### Erreur de connexion à MySQL

```
java.sql.SQLException: Access denied for user 'root'@'localhost'
```

**Solution** : Vérifier les identifiants MySQL dans `application.yml`

### Le Service Voiture ne récupère pas les données client

- Vérifier que le Service Client est démarré
- Vérifier que le Gateway est démarré et enregistré dans Eureka
- Consulter les logs pour voir les messages d'erreur RestTemplate

### Port déjà utilisé

```
Port 8080 was already in use
```

**Solution** : 
- Arrêter le processus utilisant le port
- Ou modifier le port dans `application.yml`

## 📚 Concepts clés

### Service Discovery avec Eureka

Eureka permet aux services de s'enregistrer et de se découvrir dynamiquement sans configuration d'URL en dur. Chaque service s'enregistre au démarrage et peut découvrir les autres services.

### API Gateway Pattern

Le Gateway fournit un point d'entrée unique pour tous les clients. Il route les requêtes vers les services appropriés, permettant :
- Load balancing
- Authentification centralisée
- Limitation de débit
- Agrégation de requêtes

### Communication inter-services avec RestTemplate

RestTemplate permet les appels HTTP synchrones entre services. Dans ce projet, le Service Voiture utilise RestTemplate pour récupérer les données client et enrichir sa réponse.

**Alternative moderne** : WebClient (réactif) ou OpenFeign (déclaratif)

### Convention de nommage des services

Les noms de services dans Eureka (`SERVICE-CLIENT`, `SERVICE-CAR`) sont utilisés par le Gateway pour le routage automatique.

## 🔄 Améliorations possibles

- [ ] Implémenter OpenFeign à la place de RestTemplate
- [ ] Ajouter Spring Cloud Config pour la gestion centralisée des configurations
- [ ] Implémenter Circuit Breaker avec Resilience4j
- [ ] Ajouter Spring Security pour l'authentification/autorisation
- [ ] Implémenter un service de logs centralisé (ELK Stack)
- [ ] Ajouter Docker et Docker Compose pour le déploiement
- [ ] Implémenter des tests d'intégration complets
- [ ] Ajouter Swagger/OpenAPI pour la documentation des APIs

## 📄 Licence

Ce projet est un travail pratique éducatif (TP-20).

## 👥 Auteur

Projet réalisé dans le cadre du cours d'Architecture Microservices - 5IIR.

---

**Note** : Ce projet utilise `create-drop` pour Hibernate, ce qui signifie que les données sont perdues à chaque redémarrage. Pour la production, utiliser `update` ou `validate`.
