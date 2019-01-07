# Communications de base Webservices <=> apps

## IO site

- Recevoir une demande de nouveau jeu
- Créer un channel de broadcast
- Envoyer l'id du channel au client SITE
- Envoyer une demande de nouveau jeu au client RASPBERRY
- Recevoir réponse de nouveau jeu du client RASPBERRY
- Envoyer un broadcast `GameCreationSuccess` au SITE

### Recevoir une demande de nouveau jeu

HTTP :

/api/game/new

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

Processus:

- Recevoir demande
- Créer `game` dans la DB
- Envoyer demande à raspberry
- démarrer listener de réponse du raspberry
- envoyer réponse du endpoint

Data model:

Création d'un `model` game

||games
:---:|:---
PK|*id*
||name
||status

### Envoyer confirmation nouveau jeu

> *__notice__:En attente de formation sur websocket*

## IO Raspberry

- Envoyer demande de nouveau jeu
- Récupérer confirmation de nouveau jeu
