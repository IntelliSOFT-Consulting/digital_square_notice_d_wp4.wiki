## Overview
Shared health record repository

Access via http://45.33.84.72:8095

## Security
The [HAPI FHIR JPA Server](https://github.com/hapifhir/hapi-fhir-jpaserver-starter) is secured using Oauth2 and [Interceptor framework](https://hapifhir.io/hapi-fhir/docs/security/introduction.html) using [keycloak](https://www.keycloak.org/) and [OpenID](https://openid.net/connect/)

>OAuth2 is a framework that allows an application to access a user's data on another server, without that application needs to have a copy of the user's credentials on that system.

At high level, the diagram below shows how the authentication process works.

![Authentication process](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/hapi-fhir-authentication.png)

## Keycloak
> Open source identity and access management for modern applications. Add authentication to applications and secure services with minimum fuss. No need to deal with storing users or authenticating users. It's all available out of the box.

Access keycloak demo administration console: http://45.33.84.72:9090/auth