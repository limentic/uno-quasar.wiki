### Pourquoi faire un tchat ?

Avant d'attaquer le développement de mon jeu, et ne connaissant que très peu la programmation en temps réel, j'ai du monter en compétence sur ce domaine. 
C'est pour cela que j'ai décider de réaliser un petit tchat.

### Pourquoi socket.io ?

Le protocole HTTP est par définition un protocole _« requête -> réponse »_, il ne peut pas faire de temps réel, enfin du moins pas sans _« bidouiller »_. C’est pour cela que j’utilise des WebSockets.

Un WebSocket, permet une communication en temps réel entre un navigateur et un serveur. Le client envoie une requête HTTP pour « upgrade » la connexion en WebSocket, c’est le processus de _« handshaking »_, si le serveur est compatible, les deux parties sont connectées et peuvent s’envoyer des données.
On passe donc d’un schéma _« requête -> réponse »_ à un schéma _« orienté évènement »_, car aussi bien le serveur, que le client peut envoyer des données.

Socket.io est une librairie qui, utilise les WebSockets, pour permettre cette connexion temps-réel. Et oui, je dit bien **utiliser**, car Socket.io n’est **PAS** une librairie qui implémente bêtement ce protocole.

Alors pourquoi utiliser Socket.io et pas une autre librairie comme µWebSocket, et bien car Socket.io fait plus, bien plus.
Il permet de savoir si une des deux parties s’est déconnecté (car ce n’est pas standard en WS), si les messages ont bien été reçus (idem, cela ne fait pas partie des specs de WS) et surtout il permet de faire du temps réel même si le navigateur du client ne supporte pas les WebSockets ! Ce qui est quand même très fort ! La librairie implémentes des « bidouillages » comme dit plus haut pour y arriver et faire passer la connexion en HTTP. 
Ce qui peut être très pratique si les WS, se retrouvent bloqués par un proxy par exemple.

De plus, le projet est stable et est en développement depuis 8 ans, tout ces éléments m’ont poussé à utiliser Socket.io.

### Ce que ça m'a appris ?

Ce petit chat m’aura appris les éléments de base :

- Comment mettre en place coté serveur mais aussi client cette solution.
- Les principes de base (on, emit et broadcast)

### Code

Et pour finir voici le code :

index.js
```js
const express = require('express')
const app = express()
const http = require('http')
const server = http.createServer(app)
const { Server } = require("socket.io")
const io = new Server(server)

app.get('/', (req, res) => {
    res.sendFile(__dirname + '/index.html')
})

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

server.listen(3000, () => {
    console.log('listening on *:3000')
})
```

index.html
```html
<html>
  <head>
    <title>Socket.IO chat</title>
    <style>
      body { margin: 0; padding-bottom: 3rem; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }

      #form { background: rgba(0, 0, 0, 0.15); padding: 0.25rem; position: fixed; bottom: 0; left: 0; right: 0; display: flex; height: 3rem; box-sizing: border-box; backdrop-filter: blur(10px); }
      #input { border: none; padding: 0 1rem; flex-grow: 1; border-radius: 2rem; margin: 0.25rem; }
      #input:focus { outline: none; }
      #form > button { background: #333; border: none; padding: 0 1rem; margin: 0.25rem; border-radius: 3px; outline: none; color: #fff; }

      #messages { list-style-type: none; margin: 0; padding: 0; }
      #messages > li { padding: 0.5rem 1rem; }
      #messages > li:nth-child(odd) { background: #efefef; }
    </style>
  </head>
  <body>
    <ul id="messages"></ul>
    <form id="form" action="">
      <input id="input" autocomplete="off" /><button>Send</button>
    </form>

  <script src="/socket.io/socket.io.js"></script>
  <script>
    var socket = io()

    var form = document.getElementById('form')
    var input = document.getElementById('input')

    form.addEventListener('submit', function(e) {
      e.preventDefault()
      if (input.value) {
        socket.emit('chat message', input.value)
        input.value = ''
      }
    })

    socket.on('chat message', function(msg) {
      var item = document.createElement('li')
      item.textContent = msg
      messages.appendChild(item)
      window.scrollTo(0, document.body.scrollHeight)
    })
  </script>
  </body>
</html>
```