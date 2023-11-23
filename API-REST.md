# 📍 Description

A Symfony 6 + API Platform / REST API service that is used by the [angular-front-end](https://github.com/mfanjaud/technical-test-fullstack/tree/master/angular-front-end) and connected to a MariaDB SQL Database with docker.


***

## Database Model

![](https://lucid.app/publicSegments/view/431c72b3-2295-4985-bb05-149be673dd67/image.png)

***

## Configuration

### Stack
- Symfony 6
- PhP 8

### Bundles 
- Api Platform 3
- Doctrine
- Lexik/jwt-authentication-bundle 
- Nelmio/cors-bundle

***

## Get Started

_Prerequisites_
_Install Composer, [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/install)._

`symfony check:requirements`

### Install Dependencies

`composer install`

### Configure Database, Environment Variables

mount and run docker container: 

`docker compose up`

create database:

`symfony console doctrine:database:create`

### Use fixture data

`symfony console doctrine:fixtures:load`

### Generate the SSL keys (for token generation)

`symfony console lexik:jwt:generate-keypair`

### Run Project

`symfony server:start`

***

## Test

Local [swagger](http://127.0.0.1:8000/api) access.

Local link [DB](http://localhost:8080/?server=mysql).
_(login: root, password: root)_

All Api request can be tested here [postman](https://marion-fanjaud.postman.co/workspace/My-Workspace~f11aea41-2c5e-44a1-8525-c6885e6aab52/collection/12467729-c4d6938c-3dd5-451d-bef3-9250d05b96f4?action=share&creator=12467729)

To test you need to start by creating a user :

`POST https://localhost:8000/api/users`

Body Json example : 

`{
    "username": "tesdgfdfedftPass8",
    "email": "mariefrdfgeon14@test.fr",
    "password": "testPass",
    "confirmPassword": "tesPass2"
}
`
