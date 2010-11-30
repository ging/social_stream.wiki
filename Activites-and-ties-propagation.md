# Activities and Ties propagation
[Needs translation] Lo pongo de momento en español porque ya me parece un tema suficientemente lioso como para andar cometiendo errores en la traducción y complicándolo aún más.

[Duda] 
Hemos hablado todo el rato de que cuando un User recibe una Activity, se la guarda. Sin embargo, cuando un Group la recibe, revisa el TTL y el broadcast_mode. Es decir, únicamente los Groups actúan de puntos de difusión.

Está claro que esa descripción es perfectamente razonable si nos limitamos únicamente a mensajes privados entre actores. Sin embargo ... una Activity es algo más general. 

Si tenemos una Activity que es "A *pide ayuda a* B" (entiendo que son algo así) y se lo envía a B con un TTL=2  permitiendole hacer broadcast, si es un Group, hará broadcast, pero si es un User no. ¿Podría ser interesante entender que ciertas Activities pueden ser difundidas (modelado con broadcast_mode) por usuarios a través de sus Ties, que al fin y al cabo, son similares a los de un grupo? El resultado hipotético podría ser "A *pide ayuda a" B y B *le pide su apoyo a* C".

Es interesante porque abajo hago comentarios como *TTL = 1 es similar a "solo mis amigos"*. Sin embargo, no es cierto, pues si soy un User yo no reenviaré nada a mis amigos, únicamente los Group lo harán, en cuyo caso sería más bien *"solo mis miembros"*.
[/Duda]

[atd] Sí, es interesante que los usuarios reenvíen también. Tanto grupos como usuarios (u otro tipo de actores futuros, como serán los eventos) deberían de tratarse con las mismas reglas. Todos pueden "reenviar" las actividades a quien esté interesado en ellas.

En el caso de un usuario, puede recibir un mensaje que es sólo para él, o otro que es para sus amigos y se rebotaría a todos los amigos del receptor.


## Tie, Activity and TieActivity
[Needs translation] Cuando un Actor genera o recibe un Activity, ésta tiene asociado un Tie. La Relation de dicho Tie ha permitido que la Activity le haya sido enviada desde otro Actor o que nos permite enviársela. Esta asociación se guarda en un TieActivity. El TieActivity guardará datos como: ¿ha "leído" el Actor receptor la Activity?, ¿ha borrado el Actor la Activity?, ¿es un borrador aún (el borrador quizá debería ir en la activity, quizá sea parecido al TTL)?. De esta manera, el TieActivity actúa como monitor del uso que hace el Agent de la Activity que ha recibido.

[IMAGE]

Dos de los campos más importantes de la tabla TieActivity son *time_to_live* y *broadcast_mode*. Con ambos valores modelamos el alcance teórico de la actividad, es decir, el conjunto de Actores que potencialmente recibirán la actividad. Ya veremos, en la fase dos, que es posible que estos Actors realmente no deseen recibirla, pero en la primera fase estarán marcados como hipotéticos receptores.

*TTL* o *time_to_live*  modela la profundidad que va a alcanzar nuestro mensaje en la red social. Es el máximo número de saltos que la Activity podrá dar de Agent a Agent. De esta manera definir un TTL = 1 implica que únicamente nuestro primer destinatario lo recibirá, pues únicamente permitimos un salto. Esto es equivalente en las redes sociales actuales a un nivel de privacidad "solo mis amigos". Un TTL = 2 permite que el Agent que reciba en primer lugar la reenvíe a sus contactos, que recibirán la actividad si están interesados en ella.

*broadcast_mode* modela el tipo de difusión que va a tener la Activity. Si el Actor receptor debe guardársela para sí mismo, reenviarla a sus contactos o, a la vez, quedársela y reenviarla. *broadcas_mode* puede tener los siguientes valores:
0 - nada ??
1 - guardar
2 - reenviar al grupo
3 - guardar y reenviar al grupo

# Propagating the activities: Two phase mechanism

An idea for propagating activities is composed by two phases

## Phase 1: Reaching the potential targets

### Agent receives an activity

#### Agent generates a new activity


### Phase 2: Tie relation filtering
[Needs translation] 


# Use Cases

A tie is represented with \( t_{abp} \), where:

* *a* is an actor *A*
* *b* is another actor *B*
* *p* is a relation defined by *A* (there may be common typical relations defined in the system, but we will use particular ones)

## Prioritary cases

This cases must be supported at November, 30

### Case 1: A sends a private message to B

[TTL=1, broadcast_mode=1]

<table>

<tr>
<th>id</th>
<th>original?</th>
<th>tie</th>
</tr>

<tr>
<td>1</td>
<td>true</td>
<td> \( t_{abp} \) </td>
</tr>

<tr>
<td>2</td>
<td>false</td>
<td> \( t_{bap} \) </td>
</tr>

</table>

### Case 2: G sends a private message to A

<table>

<tr>
<th>id</th>
<th>original?</th>
<th>tie</th>
</tr>

<tr>
<td>1</td>
<td>true</td>
<td> \( t_{gap} \) </td>
</tr>

<tr>
<td>2</td>
<td>false</td>
<td> \( t_{agp} \) </td>
</tr>

</table>


### Case X: A sends a private message to G

<table>

<tr>
<th>id</th>
<th>original?</th>
<th>tie</th>
</tr>

<tr>
<td>1</td>
<td>true</td>
<td> \( t_{agp} \) </td>
</tr>

<tr>
<td>2</td>
<td>false</td>
<td> \( t_{gap} \) </td>
</tr>

</table>

### Case X: A a posts a photo to friend B. All friends of A and B can see the photo. Others cannot.

A has [ B, C ] as friend

B has [ A, D ] as amigo

A posts a photo to B as friend

[A, B, C, D] receive the photo

E cannot see the foto

<table>

<tr>
<th>id</th>
<th>original?</th>
<th>tie</th>
</tr>

<tr>
<td>1</td>
<td>true</td>
<td> \( t_{abf} \) </td>
</tr>

<tr>
<td>2</td>
<td>false</td>
<td> \( t_{acf} \) </td>
</tr>

<tr>
<td>3</td>
<td>false</td>
<td> \( t_{baa} \) </td>
</tr>

<tr>
<td>4</td>
<td>false</td>
<td> \( t_{bda} \) </td>
</tr>

</table>


## Other cases

These cases are not currently implemented in any social network system.

They are based on user-defined relations. Users and group define their own relations, with a custom name, 
permissions and other characteristics. We must not rely on system-defined relations.

### User cases

#### Case X: Several types of user relations

User A manages two groups of people, friends and work. She shares a photo with party buddies, but does not
want her work collegues access it.

A has B as friend

A has C as work

A posts a photo with friends

B receives the photo

C cannot see the foto

<table>

<tr>
<th>id</th>
<th>original?</th>
<th>tie</th>
</tr>

<tr>
<td>1</td>
<td>true</td>
<td> \( t_{aaf} \) </td>
</tr>

<tr>
<td>2</td>
<td>false</td>
<td> \( t_{abf} \) </td>
</tr>

<tr>
<td>X</td>
<td>X</td>
<td> \( t_{acw} \) </td>
</tr>

</table>

### Case X: posting on other's wall

A has B as work colleague

B has C as friki collegue

B has D as relative

A posts to B some interesting technical issue about their work

A wants other work collegues has access to her post, the former case

A does not care who more access it

B would want other friki colleagues see this technical post

Solutions:

* B should moderate his wall, setting who can see it (read, activity), who can post to it (create, activity). He could also re-send (re-twit or re-share) some contents to other users or in his wall.


### Group cases

#### Case X: A group sends a private message to another Group

To a Group through another group maybe?

#### Case X: A group publish in its wall for some audience

G has [ A, B, C ] as members

G published something on its wall, only for members.


#### Case X: A member publishes a document on the group's wall, only for members

G has [ A, B, C ] as member

A has G as ??

A publishes a document on group's wall, and she wants it to be accessed by G members only


### Other cases

### Case X:A makes a post to B about a party that must not be seen by her boss

A has B as party

B has A as juerga

A has C as boss

B has C as boss

C has A as employee

C has B as employee

A post B a photo about party

B should receive photo

C should not receive photo

[IMAGE]

<table>

<tr>
<th>id</th>
<th>original?</th>
<th>tie</th>
</tr>

<tr>
<td>1</td>
<td>true</td>
<td> \( t_{abp} \) </td>
</tr>

<tr>
<td>2</td>
<td>false</td>
<td> \( t_{baj} \) </td>
</tr>

</table>

### Case X:A makes a post to B about a party that must be seen by other party friends, but not be seen by her boss

A has [ B, D ] as party

B has [ A, E ] as juerga

A has C as boss

B has C as boss

C has A as employee

C has B as employee

D has A as fiestero

E has B as colega

A post B a photo about party

[ B, D, E ] should receive photo

C should not receive photo

[IMAGE]

<table>

<tr>
<th>id</th>
<th>original?</th>
<th>tie</th>
</tr>

<tr>
<td>1</td>
<td>true</td>
<td> \( t_{abp} \) </td>
</tr>

<tr>
<td>2</td>
<td>false</td>
<td> \( t_{baj} \) </td>
</tr>

<tr>
<td>3</td>
<td>false</td>
<td> \( t_{daf} \) </td>
</tr>

<tr>
<td>4</td>
<td>false</td>
<td> \( t_{bec} \) </td>
</tr>

</table>


