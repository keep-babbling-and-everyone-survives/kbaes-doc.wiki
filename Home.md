# Keep Babbling and Everyone Survives

Bienvenue dans le wiki KBAES

## Le Projet

KBAES est un jeu collaboratif de désamorçage de bombe. Deux équipes communiquent autour d'un livret et d'un objet explosif. Les deux parties sont synchronisée via une interface web, qui permet de gérer les règles, lancer des parties, et suivre leur avancement.

## 1st Milestone

KBAES devra être jouable, proposer au moins 1 ou 2 modules différent, un livret amusant.

## Architecture

![Global architecture](https://github.com/keep-babbling-and-everyone-survives/kbaes-doc/blob/master/res/Archi.png)

Le contrôle de la partie revient au site web. Les options de lancer et suivre un jeu seront proposées. L'API propose des routes de contrôle pour les features du site web, et une interface de service à laquelle le Raspberry se connecte. L'interface de service permet de demander le lancement de modules, de controller le déroulement de la partie sur l'objet connecté (attente de réponses, timers, victoire/défaite).

## Stack technique

Web Services:

- LAMP
- Laravel 5.7
  - predis/predis ^1.1
  - laravel/passport ^7.0
  - laravel-echo-server 
- Redis 5.0.3
- laravel-echo-server @1.5.0

WebSite:

- React Redux
- Laravel echo ^1.5.2
- Socket.io client ^2.2

Objet:

- Raspberry Pi 3B+
- Raspbian 9
- Python 3
  - Tornado
    - Tornadis