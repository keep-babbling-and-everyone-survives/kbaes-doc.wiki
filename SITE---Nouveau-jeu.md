# Demander la création d'un nouveau jeu depuis le site

Que se passe-t'il quand on clique sur "nouveau jeu"

## Requêter l'API

Nouveau jeu poste une requête HTTP vers l'api, route: `/api/game/start/`

Requête:  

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
La création d'un nouveau jeu se solde par la création d'un channel de communication entre l'API et le SITE. Se connecter à ce channel grâce à `laravel-echo`.

## Accéder nouveau jeu

Quand le jeu est créé, atteindre une page de jeu. Sur cette page, souscrire au channel dont l'id a été donnée par l'API (`game.xxxxxxxxx`).