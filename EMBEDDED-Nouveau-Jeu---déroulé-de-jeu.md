# Recevoir une demande de nouveau jeu et dérouler le jeu en communication avec l'API

## Résumé dialogue

API|BOARD
---|---
Un nouveau jeu a été demandé, avec telles options et tels rulesets||
||*__OK__* Je n'ai pas de jeu en cours et tout est bien branché, je lance le jeu
||*__KO__* J'ai déjà un jeu en cours ou un problème de branchements ou pas les modules demandés, ne lance pas le jeu.
*__OK__* Je lance le jeu, commence avec ce ruleset||
*__KO__* J'arrête tout, je passe le jeu en "aborted"||
||*__OK__* J'ai lancé le premier ruleset, et l'utilisateur a répondu *ça*, ce qui est {juste\|faux}
*__OK__* J'ai bien enregistré cette réponse. L'utilisateur a {gagné\|perdu\| continue}, s'il continue, c'est avec ce ruleset ||