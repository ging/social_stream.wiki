**Emanagement** it's a **ruby** script that provides important functions to manage ejabberd rosters and other features using ejabberdctl, a control interface of [Ejabberd](http://www.ejabberd.im/) server, designed to help the administrator control the functioning of the running ejabberd daemon.  
  
&nbsp;  
We assume that the reader has some knowledge in XMPP protocol, otherwise, take a look at the [XMPP RFC](http://xmpp.org/rfcs/rfc3921.html).  
  
* Jabber Identifiers (JIDs) uniquely identify individual entities in the Jabber network. [Read more](http://xmpp.org/extensions/xep-0029.html).   
   
* In XMPP, one's contact list is called a **roster**, which consists of any number of specific roster items, each roster item being identified by a unique JID (usually of the form <contact@domain>). A user's roster is stored by the user's server on the user's behalf so that the user may access roster information from any resource.  
&nbsp;    
  
As we can see in the [Social Stream Presence architecture scheme](https://github.com/ging/social_stream/wiki/Social-Stream-Presence-schema), our Xmpp Server only stores users's roster, it don't stores usernames and passwords, the authentication service is provided by the Social Stream Rails Application, therefore we will not have registered users in our xmpp server.    
In Social Stream, the user's JID has the following structure: `slug@domain` .   
Social Stream user's slug is building from the name, converting it to lowercase and replacing spaces with underscores. For example, if the user name is "Jonh Doe", the slug will be "jonh-doe".  
If a user wants to know his slug, he can visit `http://domain/api/me` after log in, and get it from the slug's tag `<slug>user's slug</slug>`.  









1. <a href="#o1">Option 1</a>  
2. <a href="#o2">Option 2</a>  
3. <a href="#o3">Option 3</a>  
4. <a href="#o4">Option 4</a>  
5. <a href="#o5">Option 5</a>   

&nbsp;     

Coming soon...