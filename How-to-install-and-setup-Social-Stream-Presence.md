## 
## Setting up the XMPP Server
## 

## Installing Ejabberd in UNIX

You must install the ejabberd packet for UNIX:

`sudo apt-get install ejabberd`


## Installing rest-client gem

`gem install rest-client`


## Include Ejabberd modules

**mod-admin-extra** for implement many additional administrative commands using ejabberdctl:
 Copy `social_stream/presence/ejabberd/mod_admin_extra/mod_admin_extra.beam` to ejabberds module path: `/lib/ejabberd/ebin` by default.


`social_stream/presence/ejabberd/mod_sspresence/mod_sspresence.beam`


