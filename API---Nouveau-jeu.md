# Communications de base Webservices <=> apps

## Chaine de communication

- Recevoir une demande de nouveau jeu
- Créer un channel de broadcast
- Créer un jeu en DB avec un status pending
- Envoyer l'id du channel au client SITE
- Envoyer une demande de nouveau jeu au client RASPBERRY
- Recevoir réponse de nouveau jeu du client RASPBERRY
- Mettre à jour le jeu en DB
- Envoyer un broadcast `GameCreationSuccess` au SITE

### Recevoir une demande de nouveau jeu

HTTP :

`POST /api/game/new`

```json
// Headers
{
    "Authorization": "Bearer {{token}}",
    "Accept": "application/json"
}

// Body
{
    "game_options": {},
}

// Response
{
    "channel_id": ""
}
```

Data model:

||games
:---:|:---
PK|*id*
||name
||status
||channelId

## Routine création d'un jeu

- utiliser une board ID (Pas implémenté, utiliser 1 tout le temps)
- Si il y a déjà un jeu `pending` ou `running` avec cette board ID, renvoyer une 200 avec l'id du jeu
- Si il n'y a pas de jeu `pending` ou `running` avec cette board ID, créer le jeu et renvoyer une 201 avec l'id du jeu