# WHAT's Glewlwyd SSO Server
As explained in their official documentation, [Glewlwyd SSO server](https://github.com/babelouest/glewlwyd/) is described as:



## How does Glewlwyd implement Oauth 2
The _Glewlwyd SSO server_ is delivered with an [OAuth2 _plugin_](https://github.com/babelouest/glewlwyd/blob/master/docs/OAUTH2.md) providing [REST API endpoints](https://github.com/babelouest/glewlwyd/blob/master/docs/OAUTH2.md#glewlwyd-oauth-2-endpoints-specifications) designed to perform an _OAuth flow_.

### Which is the chosen OAuth flow
The _OAuth flow_ selected is the ["Resource Owner Password Credentials Grant"](https://tools.ietf.org/html/rfc6749#section-4.3) described in the RFC6749, which allows _Assistent PVI_ application to act as a _granted client_ trusted by the end user.
So _Assistent PVI_ application gathers end-user credentials and sends a request to _Glewlwyd SSO Server_ providing them and including client credentials (id and secret).
Once the credentials are checked (user and client), _Glewlwyd SSO servers_ responses with a couple of tokens (an access and a refresh ones) to _Assistent PVI_ platform, which redistribute those tokens to the client application.

### Which are these endpoints
The [OAuth2 _plugin_](https://github.com/babelouest/glewlwyd/blob/master/docs/OAUTH2.md) has two endpoints:
- [Authorization endpoint](https://github.com/babelouest/glewlwyd/blob/master/docs/OAUTH2.md#authorization-endpoint): Which is accessible from `http[s]://internal.docker.domain.link:exposed_port/api/oauth2/auth` and follows the specification given at the [_OAuth 2 schemes_ documentation entry for that _plugin_](https://github.com/babelouest/glewlwyd/blob/master/docs/OAUTH2.md#oauth-2-schemes)

- [Token endpoint](https://github.com/babelouest/glewlwyd/blob/master/docs/OAUTH2.md#token-endpoint): Which is accessible from `http[s]://internal.docker.domain.link:exposed_port/api/oauth2/token`
As tested in the Docker image, the plugin 
