# Authentication

## Bearer Authentication
After each attempt at signing in, a web application will receive a boolean value representing the success or failure of that sign-in attempt. However, transmitting username/password values either to a database or an Oauth provider is an unnecessarily intensive process in the grand scheme of things. 

To address this problem there is a secondary form of authentication known as **Bearer Tokens**

These bearer tokens are a encoded JSON object containing just enough information to validate that the user bearing the token has previously been authenticated. 

## JSON Web Tokens
JSON Web token is an open standard for securely transmitting information on the web. This information is paired with a digital signature for the purpose of the verifying the sender's identity. Because of this identity verification JSON Web Tokens are an excellent choice in use cases such as the aforementioned authorization repetition problem or anywhere else where the sender's identity should influence the functionality of the application. 