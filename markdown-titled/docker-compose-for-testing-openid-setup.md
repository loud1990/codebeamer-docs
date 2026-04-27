# Docker Compose for Testing OpenID Setup

_Source HTML: 5562879.html_

Docker Compose for Testing OpenID Setup

Codebeamer with database

Requirements

[docker](https://docs.docker.com/install/)

[docker-compose](https://docs.docker.com/compose/install/)

Available port 8080.

Start application

Create a docker-compose.yml for [Oracle](../../codebeamer/developers_guide/11756455.html#wwID0EPSQGB "Docker Compose with Oracle") database

``` Preformatted
docker-compose -f docker-compose.yml up
```

Alternatively if you would like to run the application in the background you can use:

``` Preformatted
docker-compose -f docker-compose.yml up -d
```

After docker-compose finished you can reach the application on http://localhost:8080.

Default credentials

username: bond

password: 007

Stop application

``` Preformatted
docker-compose -f docker-compose.yml down
```

or press

``` Preformatted
CTRL+c
```

If you started without it.

``` Preformatted
-d
```

Codebeamer with OpenID

Changes in 20.11

â€¢ CB_openId_client_redirectUri:

â—¦ Removed and no longer required

â—¦ The URI will be build automatically, and shown read-only on the openId admin UI

â—¦ Make sure that the host name is configured correctly in the "Outgoing Email Connection" admin section, or by environment variables

â–ª CB_mail_serverScheme=

â–ª CB_mail_localname=

â–ª CB_mail_serverPort=

Changes in 10.1

â€¢ CB_openId_enabled:

â—¦ true (default): OpenID authentication is enabled.

â—¦ false: OpenID authentication is disabled.

Changes in 10.0

New fields:

â€¢ CB_openId_automatic:

â—¦ true: Logging in automatically with OpenID.

â—¦ false: Codebeamer login page appears. You can choose Login with your Codebeamer user or Login with SSO.

â€¢ CB_openId_client_resolveUserBy (comma separated values).

â—¦ Available options: email, eauthid, username.

Changes in 9.4

CB_openId_client_issuer became CB_openId_server_issuer

CB_openId_client_redirectUris became CB_openId_client_redirectUri.

New fields:

â€¢ CB_openId_introspection_clientId

â€¢ CB_openId_introspection_clientSecret

â€¢ CB_openId_forceOAuth if this is true, then access to the [REST API (v1)](../../codebeamer/developers_guide/117612.html#wwID0EB2IEB "REST API (v1)") requires an [OAuth2](https://oauth.net/2)![](../../codebeamer/images/out_336.png)[access token](https://oauth.net/2/bearer-tokens)![](../../codebeamer/images/out_336.png). Default is false, which means [Basic](https://en.wikipedia.org/wiki/Basic_authentication)![](../../codebeamer/images/out_336.png) and [Digest](https://en.wikipedia.org/wiki/Digest_access_authentication)![](../../codebeamer/images/out_336.png) authentication are also allowed, but will only work for (technical) user accounts, where a password is set.

â€¢ CB_openId_reuseDefaultAccount if this is true, then the default/initial system admin account ("bond") will be reused for the first user, that logins in via OpenID Connect, making this user the default system administrator. Default is false.

â€¢ CB_openId_cacheSuccessTTL the time successful OAuth2 access token introspections should be cached, e.g. 1:30h, 20min or 90s. Default is 10min.

â€¢ CB_openId_cacheFailureTTL the time unsuccessful OAuth2 access token introspections should be cached. Default is 15min.

Requirements for Google OAuth 2.0

[docker](https://docs.docker.com/install/)![](../../codebeamer/images/out_336.png)

[docker-compose](https://docs.docker.com/compose/install/)![](../../codebeamer/images/out_336.png)

[Google OAuth 2.0 credentials](https://support.google.com/googleapi/answer/6158849)![](../../codebeamer/images/out_336.png)

``` Preformatted
You need to set

Authorized redirect URIs to http://localhost:8080/login.spr

Authorized JavaScript origins to http://localhost:8080
```

Available port 8080,

Configuration

You have to set the following data in:

``` Preformatted
./config/openid.env

CB_openId_client_clientId=yourClientId

CB_openId_client_clientSecret=yourClientSecret

CB_openId_client_clientName=yourClientName
```

where:

â€¢ yourClientId is the clientId that you received in Google API Console.

â€¢ yourClientSecret is the clientSecret that you received in Google API Console.

â€¢ yourClientName is the clientName that you set in Google API Console.

List of available environment variables

â€¢ CB_openId_enabled

â€¢ CB_openId_automatic

â€¢ CB_openId_client_resolveUserBy

â€¢ CB_openId_client_clientId

â€¢ CB_openId_client_clientSecret

â€¢ CB_openId_client_clientName

â€¢ CB_openId_client_tokenEndpointAuthMethod

â€¢ CB_openId_client_scope

â€¢ CB_openId_client_redirectUri

â€¢ CB_openId_client_userName

â€¢ CB_openId_introspection_clientId

â€¢ CB_openId_introspection_clientSecret

â€¢ CB_openId_server_issuer

â€¢ CB_openId_server_authorizationEndpointUri

â€¢ CB_openId_server_endSessionEndpoint

â€¢ CB_openId_server_introspectionEndpointUri

â€¢ CB_openId_server_jwksUri

â€¢ CB_openId_server_revocationEndpointUri

â€¢ CB_openId_server_tokenEndpointUri

â€¢ CB_openId_server_userInfoUri

â€¢ CB_openId_reuseDefaultAccount

â€¢ CB_openId_cacheFailureTTL

â€¢ CB_openId_cacheSuccessTTL

â€¢ CB_openId_forceOAuth

Configuration for Google OpenID Server

``` Preformatted
CB_openId_client_clientId=yourClientId

CB_openId_client_clientSecret=yourClientSecret

CB_openId_client_clientName=yourClientName

CB_openId_client_tokenEndpointAuthMethod=SECRET_BASIC

CB_openId_client_scope=openid,profile,email

CB_openId_client_userName=sub,name

CB_openId_server_issuer=https://accounts.google.com

CB_openId_server_authorizationEndpointUri=https://accounts.google.com/o/oauth2/v2/auth

CB_openId_server_endSessionEndpoint=https://accounts.google.com/logout

CB_openId_server_introspectionEndpointUri=https://www.googleapis.com/oauth2/v3/tokeninfo

CB_openId_server_jwksUri=https://www.googleapis.com/oauth2/v3/certs

CB_openId_server_revocationEndpointUri=https://oauth2.googleapis.com/revoke

CB_openId_server_tokenEndpointUri=https://oauth2.googleapis.com/token

CB_openId_server_userInfoUri=https://openidconnect.googleapis.com/v1/userinfo
```

CB_openId_client_userName specified the attribute from the openID response that will be used as a username in Codebeamer application. It is a comma separated list.

Start application

``` Preformatted
docker-compose -f docker-compose.mysql.openid.yml up
```

Alternatively if you would like to run the application in the background you can use:

``` Preformatted
docker-compose -f docker-compose.mysql.openid.yml up -d
```

You can reach the application on http://localhost:8080 and you will be redirected to Google's authentication page.

After you logged in to your Google account you will be redirected to http://localhost:8080 (Codebeamer) and you will see your newly created user's page.

Stop application

``` Preformatted
docker-compose -f docker-compose.mysql.openid.yml down
```

Click:

``` Preformatted
CTRL+c
```

If you started it without

``` Preformatted
-d
```

Was this helpful?
