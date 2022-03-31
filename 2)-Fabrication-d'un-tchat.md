### Pourquoi faire un tchat ?

Avant d'attaquer le développement de mon jeu, et ne connaissant que très peu la programmation en temps réel, j'ai du monter en compétence sur ce domaine. 
C'est pour cela que j'ai décider de réaliser un petit tchat.

### Pourquoi socket.io ?

Le protocole HTTP est par définition un protocole _« requête -> réponse »_, il ne peut pas faire de temps réel, enfin du moins pas sans _« bidouiller »_. C’est pour cela que j’utilise des WebSockets.

Un WebSocket, permet une communication en temps réel entre un navigateur et un serveur. Le client envoie une requête HTTP pour « upgrade » la connexion en WebSocket, c’est le processus de _« handshaking »_, si le serveur est compatible, les deux parties sont connectées et peuvent s’envoyer des données.
On passe donc d’un schéma _« requête -> réponse »_ à un schéma _« orienté évènement »_, car aussi bien le serveur, que le client peut envoyer des données.

Socket.io est une librairie qui utilise les WebSockets pour permettre une connexion en temps réel.
Et oui, je dit bien **utiliser** car Socket.io n’est **PAS** une librairie qui implémente bêtement ce protocole.
Alors pourquoi utiliser Socket.io et pas une autre librairie comme µWebSocket ? 

Socket.io fait plus, bien plus ! 
Il permet de savoir si une des deux parties s’est déconnecté _(car ce n’est pas standard en WS)_, si les messages ont bien été reçus _(idem, cela ne fait pas partie des specs de WS)_ et surtout il permet de faire du temps réel même si le navigateur du client ne supporte pas les WebSockets !

La librairie implémentes des « bidouillages » comme dit plus haut pour y arriver et faire passer la connexion en HTTP. 
Ce qui peut être très pratique si les WS, se retrouvent bloqués par un proxy par exemple.

Le projet est stable et est en développement depuis 8 ans, c'est tout ces éléments m’ont poussé à utiliser Socket.io.

### Ce que ça m'a appris ?

Ce petit tchat m’aura appris les éléments de base :

- Comment mettre en place Socket.io.
- Les principes de base _(on, emit et broadcast)_ que vous comprendrez en lisant le code.

### Code

Et pour finir voici le code :

index.js
```js
// Déclaration des dépendances
const express = require('express')
const app = express()
const http = require('http')

// Instanciation d'un serveur Express
const server = http.createServer(app)
const { Server } = require("socket.io")

// On attache Socket.io au serveur Express
const io = new Server(server)

// On sert les fichiers statiques avec Express
app.get('/', (req, res) => {
    res.sendFile(__dirname + '/index.html')
})

// C'est ici qu'on déclare les routes Socket.io.
// On demande au serveur d'écouter les différentes routes et de déclencher une action au besoin grâce au on.
io.on('connection', (socket) => {
    console.log('a user connected')
    socket.on('chat message', (msg) => {
        console.log('message: ' + msg)
        io.emit("chat message", msg);
    })
    socket.on('disconnect', () => {
        console.log('user disconnected')
    })
})

// On démarre Express.
server.listen(3000, () => {
    console.log('listening on *:3000')
})
```

index.html
```html
<html>
  <head>
    <title>Socket.IO chat</title>
  </head>
  <body>
    <ul id="messages"></ul>
    <form id="form" action="">
      <input id="input" autocomplete="off" /><button>Send</button>
    </form>
  
  <!-- On importe la librairie Socket.io-->
  <script src="/socket.io/socket.io.js"></script>
  <script>
    // Ici on déclare une nouvelle instance de Socket.io
    let socket = io()

    let form = document.getElementById('form')
    let input = document.getElementById('input')

    form.addEventListener('submit', function(e) {
      e.preventDefault()
      if (input.value) {
        // Qu'importe son origine, la fonction emit nous permet d'envoyer un message.
        socket.emit('chat message', input.value)
        input.value = ''
      }
    })

    socket.on('chat message', function(msg) {
      let item = document.createElement('li')
      item.textContent = msg
      messages.appendChild(item)
      window.scrollTo(0, document.body.scrollHeight)
    })
  </script>
  </body>
</html>
```