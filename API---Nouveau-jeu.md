# Communications de base Webservices <=> apps

## IO site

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

Création d'un `model` game

||games
:---:|:---
PK|*id*
||name
||status
||channelId

### Envoyer confirmation nouveau jeu

> *__notice__:En attente de formation sur websocket*

## IO Raspberry

- Envoyer demande de nouveau jeu
- Récupérer confirmation de nouveau jeu
