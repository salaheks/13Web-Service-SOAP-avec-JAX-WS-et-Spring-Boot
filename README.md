# WebService SOAP avec Spring Boot et Apache CXF

## Description
Ce projet est une application de service web SOAP développée avec Spring Boot et Apache CXF. Il permet de gérer des comptes bancaires (COURANT et EPARGNE) à travers une interface SOAP.

## Technologies Utilisées
- **Spring Boot 3.1.5** - Framework principal
- **Apache CXF 4.0.2** - Pour les services web SOAP
- **Spring Data JPA** - Gestion de la persistance
- **H2 Database** - Base de données en mémoire
- **Lombok** - Simplification du code Java
- **Maven** - Gestion des dépendances
- **Java 17** - Langage de programmation

## Structure du Projet
```
src/main/java/com/example/demo/
├── DemoApplication.java              # Application principale Spring Boot
├── config/
│   └── CxfConfig.java                # Configuration Apache CXF
├── entities/
│   ├── Compte.java                   # Entité JPA avec annotations JAXB
│   └── TypeCompte.java               # Enum (COURANT, EPARGNE)
├── repositories/
│   └── CompteRepository.java         # Repository JPA
└── ws/
    └── CompteSoapService.java        # Service SOAP
```

## Fonctionnalités

Le service web expose les opérations suivantes :

1. **getComptes()** - Récupérer tous les comptes
2. **getCompteById(Long id)** - Récupérer un compte par son ID
3. **createCompte(double solde, TypeCompte type)** - Créer un nouveau compte
4. **deleteCompte(Long id)** - Supprimer un compte

## Prérequis
- Java 17 ou supérieur
- Maven 3.6+

## Installation et Exécution

### 1. Cloner le projet
```bash
git clone <repository-url>
cd WebService_SOAP_JAX-WS_SpringBoot
```

### 2. Compiler le projet
```bash
mvn clean install
```

### 3. Lancer l'application
```bash
mvn spring-boot:run
```

L'application démarre sur le port **8082**.

## Accès aux Services

### WSDL
Le fichier WSDL est accessible à l'adresse :
```
http://localhost:8082/services/ws?wsdl
```

### Console H2
La console H2 est disponible pour gérer la base de données :
```
URL: http://localhost:8082/h2-console
JDBC URL: jdbc:h2:mem:testdb
Username: sa
Password: (laisser vide)
```

## Tests avec SoapUI

### Configuration
1. Ouvrir SoapUI
2. Créer un nouveau projet SOAP
3. Utiliser le WSDL : `http://localhost:8082/services/ws?wsdl`

### Exemples de Requêtes SOAP

#### Créer un compte
![Create Compte](Screen/create-compte.png)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ws="http://ws.demo.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:createCompte>
         <solde>1000.0</solde>
         <type>COURANT</type>
      </ws:createCompte>
   </soapenv:Body>
</soapenv:Envelope>
```

#### Récupérer tous les comptes
![Get Comptes](Screen/get-compte.png)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ws="http://ws.demo.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:getComptes/>
   </soapenv:Body>
</soapenv:Envelope>
```

#### Récupérer un compte par ID
![Get Compte By ID](Screen/get-compte-by-id.png)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ws="http://ws.demo.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:getCompteById>
         <id>1</id>
      </ws:getCompteById>
   </soapenv:Body>
</soapenv:Envelope>
```

#### Supprimer un compte
![Delete Compte](Screen/delete-compte.png)

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ws="http://ws.demo.example.com/">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:deleteCompte>
         <id>1</id>
      </ws:deleteCompte>
   </soapenv:Body>
</soapenv:Envelope>
```

## Configuration

### application.properties
```properties
# Port du serveur
server.port=8082

# Configuration H2
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driverClassName=org.h2.Driver

# Configuration JPA/Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Console H2
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

## Dépendances Principales

```xml
<!-- Apache CXF pour SOAP -->
<dependency>
    <groupId>org.apache.cxf</groupId>
    <artifactId>cxf-spring-boot-starter-jaxws</artifactId>
    <version>4.0.2</version>
</dependency>

<!-- Spring Boot Starters -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

## Auteur
Développé dans le cadre d'un TP sur les services web SOAP avec Spring Boot.

## Licence
Ce projet est à usage éducatif.