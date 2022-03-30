### Cela change t'il vraiment de ce que j'utilise au travail ?

Il est vrai que j’utilise au travail, Quasar (donc Vue), ainsi que Koa qui est un fils d’Express.
On pourrait donc ce dire, il à fait du facile, rien ne change par rapport à d’habitude pour lui, il est en terrain connu.

Sauf que non.

Pour plein de raisons, au travail, nous utilisons une stack, assez ancienne qui ne peut être mise à jour comme nous le voudrions.
Ce qui fait, que lorsque j’ai monté a nouveau une stack semblable, je me suis heurté à beaucoup de nouveautés !

Déjà, Quasar est passé en version 2, et cela implique un passage à Vue 3. Les changements pourraient sembler mineurs entre la version 2 et la version 3 mais, c’est loin d’être le cas...

Si ce n’était que cela, c’est toujours pas grand chose :thinking:

Mais le gestionnaire de state, VueX, est maintenant déprécié, ce qui fait que je doit la aussi changer de store pour passer à Piñia. Qui est un peu le successeur spirituel de VueX, mais qui lui aussi change pas mal la donne.

Quand à Koa, j’ai décidé d’utiliser son père... Express.
Pourquoi ?
Eh bien, parce que après des recherches, et des échanges avec [@csuire01](https://github.com/csuire01), j’ai vite compris que même en 2022, bah Express restait un mastodonte, mais surtout une solution valable avec ÉNORMEMENT de documentation. 

Quand au reste tout est différent de ce que j’ai utilisé au paravant, excepté PostgreSQL, mais les SGBD, bien qu’ils ont leur différences sont finalement aujourd’hui presque tous identiques. Cependant je trouve que PostgreSQL reste encore le plus versatile.

### Où est le challenge dans ce projet ?

Bon finalement, j’aurais pu le faire en Rust, ce back-end... JS, Express, rien de neuf quoi ?

Encore une fois c’est un grand non (oui, désolé de vous décevoir) car dans ce projet, il y’a la dimension temps réel non négligeable _(comme exprimée auparavant avec Socket.io)_, et c’est pour cela que je vais utiliser Redis.

### Régis ?

Non Redis, pas Régis :man_facepalming:

Redis, est une base de donnée clé-valeur, qui à pour but d’être extrêmement rapide, elle n’est pas prévue pour stocker des données à long terme _(bien qu’on puisse même si c’est pas l’objectif)_.
Cela est très intéressant pour notre jeu, car même si les données vont être simple _(état du jeu de carte, mains des joueurs, score)_ on à besoin d'un accès instantané pour ne pas ralentir le jeu.

Même si oui PostgreSQL, pourrait peut être ressortir les données assez vite, ce n’est clairement pas son but à lui non plus, et le paradigme « base de donnée relationnel » ici serait trop lourd, trop contraignant.

Donc finalement c’est en ajoutant Redis, Socket.io et puis toutes les nouveautés, qui font que ce projet me sort de ma zone de confort... même si oui il est pas en Rust. 