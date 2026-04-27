# Authentication

_Source HTML: 11375898.html_

Authentication

Each call against our API must be authenticated as a registered user in the system to enable the proper permission management.

The authenticated user must:

â€¢ Be part of a User Group having Rest / Remote API - Access permission.

â€¢ have at least read permission to the requested resource in the requested state.

There are three types of authentications supported.

Basic authentication

This option uses the [HTTP basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication)![](../../codebeamer/images/out_336.png) method, where the provided username and password are encoded into the Authorization header.

![](../../codebeamer/images/11375898_1596618271733.png)

Bearer authentication

The Bearer authentication is used where [OpenID](https://en.wikipedia.org/wiki/OpenID)![](../../codebeamer/images/out_336.png) is configured as an authentication layer in Codebeamer.

It's the responsibility of the client to acquire the access token from the OpenId provider. Once the token is acquired it can be provided in the Authorization header.

![](../../codebeamer/images/11375898_1596618290587.png)

Api Key authentication

This is for internal use only.

As our internal processes are relying on our API so this method is used to authenticate between our components.

Was this helpful?
