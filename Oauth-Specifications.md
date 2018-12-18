# Identification des applications

## Laravel passport configuration

Laravel utilise Passport, une implémentation Oauth2. On le configure en "Implicit Grant Token". Une requète via client secret est effectuée pour obtenir le jeton d'identification sans validation.

## Token issue

```
POST: /oauth/token
headers: { 
    Accept: "application/json",
    Content-Type: "application/x-www-form-urlencoded"
}
body: {
    "grant_type": "client_credentials",
    "client_id": "{{Client ID}}",
    "client_secret": "{{Client Secret}}",
    "scope": "" 
}
```

La route renvoie un objet JSON:

```
{
    "token_type": "Bearer",
    "expires_in": 31536000,
    "access_token": "xxxxxxxx"
}
```

## Utilisation du token

Le token peut ensuite être utilisé dans les routes demandant l'autentification du client via Bearer: 

```
{ 
    "Authorization": "Bearer xxxxxx" 
}
```