### Un véritable défi...

La gestion d'une file d'attente peut sembler si simple de première abord... Mais c'est totalement faux !

Je me répête mais la dimension temps réel rends **TOUT** complexe !
Il faut prévoir, chaque action, de chaque joueur, à un moment précis.

Typiquement, si un joueur se déconnecte alors qu'il est simplement entré dans la file d'attente, l'issue ne sera pas la même, que si ce même joueur est déconnecté en pleine partie !

### Modèle MVC

J'ai choisi d'appliquer le paradigme Model-Vue-Controller _(MVC)_ sur ce projet.

Pourquoi ? Tout simplement car sur un projet comme celui-ci, l'utilisateur est au centre de tout, c'est lui qui fait l'action, il n'est pas passif. Ce qui fait qu'un paradigme Model-Vue-Presentation _(MVP)_ ne fonctionnerait pas ici.


### Schéma de connexion
![logigramme sur la connexion-Light](https://raw.githubusercontent.com/wiki/limentic/uno-quasar/assets/4/logigramme-connexion-light.png#gh-light-mode-only)![logigramme sur la connexion-Dark](https://raw.githubusercontent.com/wiki/limentic/uno-quasar/assets/4/logigramme-connexion-dark.png#gh-dark-mode-only)
_(C'est censé détecter le thème du navigateur 🤷)_

### Structure du back-end

Lorsqu'un joueur veut jouer il rentre un pseudo dans le champ _« Saisissez votre pseudo »_ de la page d'accueil, puis appuye sur le bouton _« Jouer »_.

Cela va lancer un appel à l'API en utilisant une reqûete HTTP sur la route :
```js
/api/connect/${PSEUDO}
```
L'api renverra `USERNAME_TAKEN` si le pseudo est déjà pris, sinon elle renverra un objet de ce type :
```json
{
  "username": "limentic",
  "playerUUID": "7a03075f-77b9-479c-b7ef-3a1e4e6bb873",
  "gameUUID": "e4b316be-e7f2-4ca6-8eae-b99aa5f9c6a0"
}
```
A la reception de cet objet le navigateur redirige le joueur sur la page `/queue`

C'est ici que la connexion en temps réel est établie.
Lorsque le joueur arrive sur la page `/queue`, le navigateur envoie une requete pour « upgrade » la connexion.

Après cela, il se met à écouter sur la route : 
```js
game-${GAME_UUID}
```
et emet sur la route `joinGame` un payload comme celui-ci :
```json
{
  "playerUUID": "7a03075f-77b9-479c-b7ef-3a1e4e6bb873",
  "gameUUID": "e4b316be-e7f2-4ca6-8eae-b99aa5f9c6a0"
}
```

Cela va permettre au serveur d'enregistrer dans Redis le joueur dans la liste des joueurs et dans la bonne partie.

Le serveur va également émettre sur la route de la partie un objet comme celui-ci :
```jsonc
{
  "action": "PLAYER_CONNECTED",
  // Ici c'est le type d'evenement emis
  "payload": "2" 
  // Ici c'est la charge utile (payload), ici le nombre de joueur mais on pourrait très bien imaginer que ça soit : un objet, un tableau, etc...
}
```
Cela permet aux navigateurs qui écoutent sur la route de la partie, de réagir en fonction des évenements.

Si un joueur se déconnecte un évenement de ce type sera émis par le serveur :
```json
{
  "action": "PLAYER_DISCONNECTED",
  "payload": "1" 
}
```

Lorsque 3 joueurs se retrouvent connectés, le serveur va préparer une autre partie en la définissant elle et son pointeur dans Redis, et également envoyer un évenement du type :
```json
{
  "action": "START_GAME",
  "payload": "10" 
}
```

Les navigateurs vont alors changer le message « En attente de x / 3 joueurs » en « La partie commencera dans x secondes » _(Ici x en fonction de la longueur définie dans le payload envoyé par le serveur.)_

Les navigateurs vont alors mettre un compte à rebours, et au bout de 10 secondes les joueurs seront redirigés sur la page `/game`.

### Démonstration
[![Youtube video showing the uno demo](https://img.youtube.com/vi/7GuIC9t0EE4/0.jpg)](https://www.youtube.com/watch?v=7GuIC9t0EE4)