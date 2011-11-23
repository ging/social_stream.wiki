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
  {mod_adhoc,    []},  
  {mod_announce, [{access, announce}]}, % recommends mod_adhoc  
  {mod_blocking,[]}, % requires mod_privacy  
  {mod_caps,     []},  
  {mod_vcard,    []},  
  {mod_sspresence, []},
  {mod_admin_extra, []},
  {mod_version,  []}  
 ]}.
```  

&nbsp;&nbsp;&nbsp;2.2. Otro




