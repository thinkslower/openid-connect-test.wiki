# Native App Profile Flow
Using password grant type

## Architecture

OpenID Provider

Relying Party 
  1. Local client
  2. Remote client

Resource Service

## Flows

1. Register OP's information on RP
  1. Host and port
  2. Initial Access Token for client registration (optional)

2. Service Discovery 

This is to get end points of registering client, authorizing, getting token, getting userinfo ...

http://10.247.99.40:8080/c2id/.well-known/openid-configuration

```json
{
  "request_parameter_supported": false,
  "claims_parameter_supported": true,
  "introspection_endpoint": "http:\/\/10.247.99.40:8080\/c2id\/token\/introspect",
  "scopes_supported": [
    "openid",
    "profile",
    "email",
    "address",
    "phone",
    "offline_access"
  ],
  "issuer": "http:\/\/10.247.99.40:8080\/c2id",
  "acr_values_supported": [
    "0"
  ],
  "authorization_endpoint": "http:\/\/10.247.99.40:8080\/c2id-login-page-js",    ###
  "display_values_supported": [
    "page",
    "popup"
  ],
  "userinfo_signing_alg_values_supported": [
    "PS384",
    "RS384",
    "HS256",
    "HS512",
    "RS256",
    "HS384",
    "PS256",
    "PS512",
    "RS512"
  ],
  "claims_supported": [      ###
    "sub",
    "iss",
    "auth_time",
    "acr",
    "name",
    "given_name",
    "family_name",
    "nickname",
    "email",
    "email_verified"
  ],
  "claim_types_supported": [
    "normal"
  ],
  "token_endpoint_auth_methods_supported": [         
    "client_secret_post",
    "private_key_jwt",
    "client_secret_jwt",
    "none",
    "client_secret_basic"
  ],
  "response_modes_supported": [
    "query",
    "fragment",
    "form_post"
  ],
  "token_endpoint": "http:\/\/10.247.99.40:8080\/c2id\/token",          ###
  "response_types_supported": [
    "code",
    "id_token",
    "id_token token",
    "code id_token",
    "code id_token token"
  ],
  "request_uri_parameter_supported": false,
  "grant_types_supported": [
    "implicit",
    "authorization_code",
    "refresh_token",
    "password",
    "client_credentials",
    "urn:ietf:params:oauth:grant-type:jwt-bearer"
  ],
  "ui_locales_supported": [
    "en"
  ],
  "revocation_endpoint": "http:\/\/10.247.99.40:8080\/c2id\/token\/revoke",
  "userinfo_endpoint": "http:\/\/10.247.99.40:8080\/c2id\/userinfo",
  "token_endpoint_auth_signing_alg_values_supported": [
    "PS384",
    "ES384",
    "RS384",
    "HS256",
    "HS512",
    "ES256",
    "RS256",
    "HS384",
    "ES512",
    "PS256",
    "PS512",
    "RS512"
  ],
  "require_request_uri_registration": false,
  "code_challenge_methods_supported": [
    "S256",
    "plain"
  ],
  "jwks_uri": "http:\/\/10.247.99.40:8080\/c2id\/jwks.json",
  "subject_types_supported": [
    "public"
  ],
  "id_token_signing_alg_values_supported": [
    "RS256",
    "RS384",
    "RS512",
    "PS256",
    "PS384",
    "PS512",
    "HS256",
    "HS384",
    "HS512"
  ],
  "registration_endpoint": "http:\/\/10.247.99.40:8080\/c2id\/clients"       ###
}
```

3. Register a public client on OP

Request:
``` json
POST /c2id/clients HTTP/1.1
Host: 10.247.99.40:8080
Content-Type: application/json
Authorization: Bearer ztucZS1ZyFKgh0tUEruUtiSTXhnexmd6     ### Initial access token
Cache-Control: no-cache
Postman-Token: 3d00e367-be0b-e98d-bede-43c2c15aa9d4

{
  "grant_types"                : [ "password" ],    ### password grant type
  "redirect_uris"              : [ "https://myapp.example.com/?callback" ],
  "token_endpoint_auth_method" : "none"             ### no need of secret for this client
}
```

Response:
```json
{
  "grant_types": [
    "password"
  ],
  "subject_type": "public",
  "application_type": "web",
  "registration_client_uri": "http://10.247.99.40:8080/c2id/clients/d2urr2ye6reko",
  "client_id_issued_at": 1469546066,
  "registration_access_token": "0hBLJbwXBwSQs8-fojqkx52gDRTNlb_r1b5F_ajYOEg.Kg",
  "token_endpoint_auth_method": "none",
  "client_id": "d2urr2ye6reko",
  "response_types": [],    ### No refresh token returned as it's public client
  "id_token_signed_response_alg": "RS256"
}
```

Local client send authenticate request with credentials to OP and get tokens
Request:
``` json
POST /c2id/token HTTP/1.1    ### The uri should come from discovered endpoints
Host: 10.247.99.40:8080
Content-Type: application/x-www-form-urlencoded
Cache-Control: no-cache
Postman-Token: c341c6d4-87f7-49e1-3e46-a365201a80da

grant_type=password&username=bob&password=secret&client_id=p4mt5lsykrp5g
```

Response:
```json
{
  "access_token": "eyJraWQiOiJzMSIsImFsZyI6IlJTMjU2In0.eyJzdWIiOiJib2IiLCJzY3AiOlsib3BlbmlkIiwiZW1haWwiLCJwcm9maWxlIl0sImNsbSI6WyIhNV84SCJdLCJpc3MiOiJodHRwOlwvXC8xMC4yNDcuOTkuNDA6ODA4MFwvYzJpZCIsImV4cCI6MTQ2OTU0ODAyNCwiY2lkIjoicDRtdDVsc3lrcnA1ZyJ9.W9XBIYeo0zo-KYuLlKlFXU9twPGsJzhhLyzIBxy24m4D8o207tfsV0p61XoJlUpxeXM8y2-ubkSX-3DNGYBPp3o0LE2GtWWZbDYwqvhU6mIbhXkhzVJnWzzYys656EhIAPrs3C-lCS4udjsQ2e52Cida40poUFMovdmbTk2b0kM",
  "scope": "openid email profile",
  "id_token": "eyJraWQiOiJzMSIsImFsZyI6IlJTMjU2In0.eyJzdWIiOiJib2IiLCJhdWQiOiJwNG10NWxzeWtycDVnIiwiYWNyIjoiMSIsImFtciI6WyJsZGFwIl0sImlzcyI6Imh0dHA6XC9cLzEwLjI0Ny45OS40MDo4MDgwXC9jMmlkIiwiZXhwIjoxNDY5NTQ4MDI0LCJpYXQiOjE0Njk1NDc0MjR9.U48bFSiPUyF6bWuw_x6SWLJ8_UDwoIMz1PymFO6zGMmghqG-uAF8SOLVMpGFtXOKtU04BiZ1jrW4ntuey5OC6iEkvqcRVLYdlFwejIdn6MqV0OLCXwG2RSPhoLqo_fj9nOIhR1rIz1pX-blmbCevSTvazoHx23MtD4SBlB1KCtY",
  "token_type": "Bearer",
  "expires_in": 600
}
```

Now user want to access a resource on one of remote clients, if local client finds the token for that remote client, then proceed. If no, do the following:

Pass tokens to Remote Client and get UserInfo via access token

Remote Client validate tokens and send back its own token. 

Proceed to access protected resource on Resource Service.

# Browser Profile Workflow