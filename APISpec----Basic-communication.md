# Communications de base Webservices <=> apps

## IO site

- Recevoir une demande de nouveau jeu
- Envoyer confirmation nouveau jeu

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
    "status": "ok/ko/pending",
    "game_id": "id"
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
