##
## Setting up the XMPP Server 
##


## Install Ejabberd in UNIX

You must install the ejabberd packet for UNIX:

`sudo apt-get install ejabberd`



## Install rest-client gem

`gem install rest-client`


## Include Ejabberd modules

* 
**mod-admin-extra** for implement many additional administrative commands using ejabberdctl:   
 Copy `social_stream/presence/ejabberd/mod_admin_extra/mod_admin_extra.beam` to ejabberds module path: `/lib/ejabberd/ebin/` by default.
* 
**mod-sspresence** to comunicate Ejabberd Server with our Social Stream Rails Application:   
 Copy `social_stream/presence/ejabberd/mod_sspresence/mod_sspresence.beam` to ejabberds module path: `/lib/ejabberd/ebin/` by default.

## Include Scripts
..... from `social_stream/presence/ejabberd/mod_sspresence/mod_sspresence.beam` to ejabberds module path: `/lib/ejabberd/ebin/` by default.


## Set up Ejabberd

&nbsp;1. Copy **ssconfig_example.cfg** from `social_stream/presence/ejabberd/conf/` to the ejabberd configuration files path: `/etc/ejabberd` by default, and rename it as **ssconfig.cfg** .  
&nbsp;&nbsp;      
&nbsp;2. Edit the file **ejabberd.cfg** located in the ejabberd configuration files path.  
&nbsp;&nbsp;  
&nbsp;&nbsp;&nbsp;2.1. Enable Ejabberd Modules   
&nbsp;&nbsp;&nbsp;Add or uncomment the following lines in the module section:  

```
%%  
%% Modules enabled in all ejabberd virtual hosts.  
%%  
{modules,  
 [  
  {mod_...,    []}, 
  {mod_http_bind, []},  
  {mod_sspresence, []},
  {mod_admin_extra, []},
  {mod_...,    []},    
 ]}.
```  

&nbsp;&nbsp;&nbsp;2.2. Define the domain served by ejabberd  
```{hosts, ["social-stream-node.com"]}.```

&nbsp;&nbsp;&nbsp;2.3. Authentication script...    

&nbsp;&nbsp;&nbsp;2.4. Allow secure communication with [TLS](http://en.wikipedia.org/wiki/Transport_Layer_Security).  
To allow this feature you need to generate a SSL certificate, if you want to generate a simple self-signed certificate for ejabberd the following instructions will help you:  
&nbsp;&nbsp;&nbsp;2.4.1 Generate a simple self-signed certificate for ejabberd  
We will use **make-ssl-cert** :
`aptitude install ssl-cert` 
The template is located in `/usr/share/ssl-cert/ssleay.cnf`, we modify it to add this line `days = 7000`, to generate a 20 years duration certificate.  
Finally we generate the certificate:  
`make-ssl-cert /usr/share/ssl-cert/ssleay.cnf /etc/ejabberd/ourcertificate.pem`


```
%%%.   ===============
%%%'   LISTENING PORTS

%%
%% listen: The ports ejabberd will listen on, which service each is handled
%% by and what options to start it with.
%%
{listen,
 [

  {5222, ejabberd_c2s, [

			%%
			%% If TLS is compiled in and you installed a SSL
			%% certificate, specify the full path to the
			%% file and uncomment this line:
			%%
			%%{certfile, "/path/to/ssl.pem"}, starttls,
			{certfile, "/etc/ejabberd/sstream.pem"}, starttls,

			{access, c2s},
			{shaper, c2s_shaper},
			{max_stanza_size, 65536}
		       ]},
```



&nbsp;&nbsp;&nbsp;2.5. Set the log level. The listeners of SocialStream Ejabberd module notify events by level 4 (info type) traces.  
```Mod {loglevel, 4}.```




