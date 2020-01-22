# OAuth

## OAuth 2.0

> As the name implies, OAuth 2.0 is the second version of the OAuth open standard. It is not backwards compatible with the first version. 

OAuth can be defined as "an open standard for access delegation". Users can grant applications access to their accounts at a number of large providers (Google, Facebook, Microsoft, etc.) to external applications that they trust in order to simplify certain processes. Sometimes this is just used for identity verification, but it is important to read the permissions you're granting carefully because those external applications effectively are you for all intents and purposes. 

## How does work?

A five-step exchange of information and validation between the client and server commonly called "handshakes". 

Steps:
1. Application directs client to the OAuth window (login using whatever - you've almost certainly seen this before).
2. User enables access
3. A code is sent from the OAuth provider to the originating application.
4. The application takes the code and directs to a different address at the OAuth provider. This address is solely responsible for exchanging that code for a token. 
5. Finally the token is used as verification for the access of the OAuth provider's API. 

> In effect, the token **is** the user. 

### Common Parameters of the Access Code
- ```response_type=code``` meaning that your server is requesting an access code in response.
- ```client_id=<your client id>``` typically the client id is registered by your application at the OAuth Provider. This parameter tells the provider which application is requesting their service.
- ```redirect_uri=<your redirect uri>``` tells the OAuth server where to redirect the client after access is granted.
- ```scope=<list of scopes>``` a list of permissions your application is requesting. 
- ```state=<anything you want>``` A place where you can pass information to your server.

### Common Parameters of the Access Token
- ```grant_type=authorization_code``` 
- ```code=<the code previously received>``` This value should be the code received from the previous step.
- ```redirect_uri=<the same value as the redirect_uri from before>``` these values must match for success.
- ```client_id=<your client id>``` again letting the OAuth provider know which registered application is requesting a token. 
- ```client_secret=<your client secret>``` A secret value to verify that the app registerd with the client id is truly the one requesting the token. 
