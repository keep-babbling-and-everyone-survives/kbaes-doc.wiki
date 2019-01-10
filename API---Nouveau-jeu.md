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
    "game_options": {
        "time": %d, // time limit in seconds
        "modules": %d // number of modules to play
    },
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

Data model:

||games
:---:|:---
PK|**id**
||name
||status
FK|*id_board*
FK|*id_user*

||rule_sets
:---:|:---
PK|**id**
||combination

||modules_rule_sets_solutions
:---:|:---
PK|**id**
FK|*id_module*
FK|*id_rule_set*
FK|*id_solution*

||modules
:---:|:---
PK|**id**
||name
||is_analog
||range_min
||range_max

||solution
:---:|:---
PK|**id**
||response

||games_rule_sets
:---:|:---
PK|**id**
FK|*id_rule_set*
FK|*id_game*
||solved
||correct

## Créer un jeu en DB avec un status pending

- utiliser une board ID (Pas implémenté, utiliser 1 tout le temps)
- Si il y a déjà un jeu `pending` ou `running` avec cette board ID, renvoyer une 200 avec l'id du jeu
- Si il n'y a pas de jeu `pending` ou `running` avec cette board ID, créer le jeu et renvoyer une 201 avec l'id du jeu

## Mettre à jour le jeu en DB

- Vérifier qu'il y a suffisamment de `Rule_Sets` appartenant à la `Board` en fonction de l'option modules
- Attach des `Rule_Sets` au `Game` aléatoirement
  - Sélectionner les `Rule_sets` qui utilisent des modules reliés à la board du game.
  - Initialiser les valeurs pivot à false (solved et correct)
- transmettre le premier `games_rule_sets` à la board, attendre sa réponse.