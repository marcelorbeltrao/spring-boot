# Spring Boot API

API RESTful construída com Spring Boot.

## Requisitos

- Java 17 ou superior
- Maven 3.6+

## Instalação

```bash
mvn clean install
```

## Desenvolvimento

```bash
mvn spring-boot:run
```

## Produção

```bash
mvn clean package
java -jar target/api-1.0.0.jar
```

## Endpoints

- `GET /` - Mensagem de boas-vindas
- `GET /health` - Health check da API
