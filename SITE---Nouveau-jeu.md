# Demander la création d'un nouveau jeu depuis le site

Que se passe-t'il quand on clique sur "nouveau jeu"

## Requêter l'API

Nouveau jeu poste une requête HTTP vers l'api, route: `POST /api/game/start/`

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
    "channel_id": "",
    "status": "{pending|running}"
}
```

Status :

- __200__ Un jeu est en cours, voila son ID.
- __201__ Il n'y a pas de jeu en cours, j'en ai créé un avec cette ID.
- __409__ Il y a un conflit interne et je ne peux pas retrouver de jeu ou en créer un nouveau. Effacer les jeux et réinitialiser la board puis réessayer.

La création d'un nouveau jeu se solde par la création d'un channel de communication entre l'API et le SITE. Se connecter à ce channel grâce à `laravel-echo`.

## Accéder nouveau jeu

Quand le jeu est créé, atteindre une page de jeu. Sur cette page, souscrire au channel dont l'id a été donnée par l'API (`game.xxxxxxxxx`).

Laravel Echo est initialisé ainsi, avec comme client "Socket.io". On ajoute les headers nécessaires à l'authentification via passport et un attribut `transports` nécessaire au passage du CORS.

```js
import Echo from "laravel-echo"
window.io = require('socket.io-client');

// Have this in case you stop running your laravel echo server

if (typeof io !== 'undefined') {
  window.Echo = new Echo({
    broadcaster: 'socket.io',
    host: window.location.hostname + ':6001',
    transports: ['websocket', 'polling', 'flashsocket'],
    auth: {
      headers: {
        Authorization: 'Bearer xxx'
      }
    }
  });
}
```

Pour souscrire à un channel, procéder comme suit:

```js
Echo.private(`game.${gameId}`)
.listen('EventName', (e) => {
    console.log(e);
});
```

- gameId est donné par la réponse API
- EventName fera partie des specs de l'API (transmises au fur et à mesure qu'on décidera)

## Etape suivant

Attendre un event GameCreatedSuccess.
Quand l'event pop, passer sur une page de status.