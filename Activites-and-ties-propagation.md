# Activities and Ties propagation
[Needs translation] Lo pongo de momento en español porque ya me parece un tema suficientemente lioso como para andar cometiendo errores en la traducción y complicándolo aún más.

[Duda] 
Hemos hablado todo el rato de que cuando un User recibe una Activity, se la guarda. Sin embargo, cuando un Group la recibe, revisa el TTL y el broadcast_mode. Es decir, únicamente los Groups actúan de puntos de difusión.

Está claro que esa descripción es perfectamente razonable si nos limitamos únicamente a mensajes privados entre actores. Sin embargo ... una Activity es algo más general. 

Si tenemos una Activity que es "A *pide ayuda a* B" (entiendo que son algo así) y se lo envía a B con un TTL=2  permitiendole hacer broadcast, si es un Group, hará broadcast, pero si es un User no. ¿Podría ser interesante entender que ciertas Activities pueden ser difundidas (modelado con broadcast_mode) por usuarios a través de sus Ties, que al fin y al cabo, son similares a los de un grupo? El resultado hipotético podría ser "A *pide ayuda a" B y B *le pide su apoyo a* C".

Es interesante porque abajo hago comentarios como *TTL = 1 es similar a "solo mis amigos"*. Sin embargo, no es cierto, pues si soy un User yo no reenviaré nada a mis amigos, únicamente los Group lo harán, en cuyo caso sería más bien *"solo mis miembros"*.
[/Duda]

## Tie, Activity and TieActivity
[Needs translation] Cuando el agente recibe una Activity o genera una esta tiene asociado un Tie (relación que ha permitido que la acción le haya sido enviada desde otro Agent o que nos permite enviársela) a través de un TieActivity. El TieActivity guardará datos como: ¿ha "leído" el Agent receptor la Activity?, ¿ha borrado el Agent agent la Activity?, ¿es un borrador aún?. De esta manera, el TieActivity actúa como monitor del uso que hace el Agent de la Activity que ha recibido.
[IMAGE]

Dos de los campos más importantes de la tabla TieActivity son *time_to_live* y *broadcast_mode*. Con ambos valores modelamos el alcance teórico de la actividad, es decir, el conjunto de usuarios que potencialmente recibirán la actividad. Ya veremos, en la fase dos, que es posible que estos Agents realmente no deseen recibirla, pero en la primera fase estarán marcados como hipotéticos receptores.

*TTL* o *time_to_live*  modela la profundidad que va a alcanzar nuestro mensaje en la red social. Es el máximo número de saltos que la Activity podrá dar de Agent a Agent. De esta manera definir un TTL = 1 implica que únicamente nuestro primer destinatario lo recibirá, pues únicamente permitimos un salto. Esto es equivalente en las redes sociales actuales a un nivel de privacidad "solo mis amigos". Un TTL = 2 permite que el Agent que reciba en primer lugar la reenvíe ...(aquí me he quedado)

## Propagating the activities: Two phase mechanism

### Phase 1: Reaching the potential targets
#### Agent receives an activity


#### Agent generates a new activity


### Phase 2: Tie relation filtering
[Needs translation] 


## Use Cases

### Case 1: An user sends a private message to another user
#### [TTL=1, broadcast_mode=1]
[IMAGE]

### Case 2: A group sends a private message to an user
[IMAGE]

### Case X: An user sends a private message to a Group
[IMAGE]

### Case X: A group sends a private message to another Group
[IMAGE]

### Case X: An user send a 
[IMAGE]

### Case X: 
[IMAGE]

### Case X: 
[IMAGE]

### Case X: 
[IMAGE]
