## Overview
Shared health record repository

Access via http://45.33.84.72:8095

### Source code

HAPI FHIR JPA Server https://github.com/IntelliSOFT-Consulting/hapi-fhir-jpaserver-starter

KeyCloak dockerfiles https://github.com/IntelliSOFT-Consulting/hpi-fhir-jpa-keycloak-docker

Keycloak code https://github.com/IntelliSOFT-Consulting/hapi-fhir-authentication

## Security
The [HAPI FHIR JPA Server](https://github.com/hapifhir/hapi-fhir-jpaserver-starter) is secured using Oauth2 and [Interceptor framework](https://hapifhir.io/hapi-fhir/docs/security/introduction.html) using [keycloak](https://www.keycloak.org/) and [OpenID](https://openid.net/connect/)

>OAuth2 is a framework that allows an application to access a user's data on another server, without that application needs to have a copy of the user's credentials on that system.

At a high level, the diagram below shows how the authentication process works.

![Authentication process](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/hapi-fhir-authentication.png)

## Keycloak
> Open source identity and access management for modern applications. Add authentication to applications and secure services with minimum fuss. No need to deal with storing users or authenticating users. It's all available out of the box.

Access keycloak demo administration console: http://45.33.84.72:9090/auth

User credentials:(**user**: admin **password**: Pa55w0rd)
* Create a realm `HAPIFHIR`
* Inside HAPIFHIR realm create a client_id `hapifhir-client`
* Create a user under the forementioned realm and remember to disable temporary password. Just for testing purposes only
## OAuth 2.0 authenticator
Access deployed instance of authenticator "Hapi-fhir-authentication": http://45.33.84.72:8084/swagger-ui.html
* Open login operation under authentication-controller,` Try it out:`
* In the request body include the user created in the keycloak.
```json
{
  "password": "123",
  "username": "test"
}
```
* The response should be OAuth 2.0 access token, copy the token.
* Configure the authorization header when accessing HAPI Client, read, write, search operations, and Vread

## Deployment
Shared health record repository "Hapi fhir jpa server" was/can be deployed using docker-compose [here](https://github.com/IntelliSOFT-Consulting/hpi-fhir-jpa-keycloak-docker/blob/main/docker-compose.yaml).

Follow this [guide](https://github.com/IntelliSOFT-Consulting/hpi-fhir-jpa-keycloak-docker/blob/main/README.md) to do a full-stack deployment using docker-compose.
