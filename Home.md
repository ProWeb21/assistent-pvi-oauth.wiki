Welcome to the _assistent-pvi-oauth_ wiki!


## Whats _Assistent PVI Oauth_ ?
This is a [Docker](https://docs.docker.com/) SSO service build upon a [Glewlwyd SSO server](https://github.com/babelouest/glewlwyd/) docker [image](https://hub.docker.com/r/babelouest/glewlwyd).
This service is also known as "Auth" (from now on), which is its inner infrastructure alias inside the [_Assistent PVI_ project](https://github.com/orgs/ProWeb21/projects/1).

## Which is the purpose of this repository ?
This _repo_ pretends to handle and track any infrastructure change on this [Docker service](https://docs.docker.com/get-started/overview/#services)

## Why does _Assistent PVI_ need "Auth"?
Because [_Assistent PVI_](https://github.com/orgs/ProWeb21/projects/1) has authenticated users, so it needs an Authorization service layer for let users sign in. In this case, the [Oauth Plugin](https://github.com/babelouest/glewlwyd/blob/master/docs/OAUTH2.md) for _Glewlwyd SSO server_ provides this capability via [JWT](https://jwt.io/) leasing management.

## Which kind of server is "Auth"?
is a server what accomplishes [RFC 6749](https://tools.ietf.org/html/rfc6749), what is the IETF spec for the _OAuth 2.0 Authorization Framework_. In deed, "Auth" provides _Assistent PVI_ an infrastructure to manage access grants, and therefore may be used to authenticate new application user sessions via _JWT_.

## How does _Assistent PVI_ consume this service?
Auth is consumed via REST API endpoints, as described in [its official documentation](https://github.com/babelouest/glewlwyd/blob/master/docs/OAUTH2.md#oauth-2-endpoints).
Each time a user signs in the _Assistent PVI_ platform for the first time\*, provides user credentials, whose are used to check for users identity against "Auth". These credentials are used to claim for an authorization to the "Auth" service. In case of obtaining that authorization, the _Assistent PVI_ request "Auth" an access and a refresh tokens, whose are provided to the end-user client, in order to emulate session conditions.

> \* **Note**: In this case, "first time" applies to any client connection without a validated session, or with expired sessions.