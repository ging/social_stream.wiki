Social Stream Presence provides everything you need for including presence and instant messaging services in your social network website, including a complete chat fully integrated with Social Stream.  
The services architecture is as shown below:  

[[/images/sspresence/main_scheme.jpg]]  


Therefore we need, in addition to the web server, a **reverse proxy** and a **xmpp server**.  
The web and xmpp server can be hosted in the same server, in this case, the gem needs to work in **local mode**, otherwise, the web and xmpp server will be hosted on different servers and the gem will work in **remote mode**.  
We will use [Ejabberd](http://www.ejabberd.im/) as Jabber/XMPP server, and [Strophe](http://strophe.im/) as javascript xmpp client, Strophe uses [BOSH](http://xmpp.org/extensions/xep-0124.html), a binding of XMPP to HTTP using long polling.  
It will not be necessary to use a specific reverse proxy, [Apache](http://www.apache.org/), [Nginx](http://wiki.nginx.org/Main) or any other will be good.  
  
Xmpp server communicates with the web server through a REST API, also, the web server can execute scripts in the xmpp server remotely (which is not necessary in local mode). The scripts provided by Social Stream Presence are written in [ruby](http://www.ruby-lang.org), but any of them can be replaced for another written in the landguage you want.  
One of this scripts: **emanagement**, provided important functions to manage ejabberd rosters and other features using ejabberdctl, a control interface of ejabberd server, designed to help the administrator control the functioning of the running ejabberd daemon. For more information read the [Emanagement guide](https://github.com/ging/social_stream/wiki/Emanagement-guide).  

Shoulders to the wheel!  
We are going to install and set up Social Stream Presence step by step:

1. <a href="#sstream_presence">Install and setting up Social Stream Presence</a> 
2. <a href="#xmpp_server">Setting up the XMPP Server</a>  
3. <a href="#reverse_proxy">Setting up the Reverse Proxy</a>  
4. <a href="#working">Get it Up and Running</a>  
5. <a href="#troubles">Troubleshooting</a>
6. <a href="#other"> Other configuration features </a>  

&nbsp;      


##
# <a name="sstream_presence">Install and setting up Social Stream Presence</a>
##  

At this point we assume that [Social Stream Base](http://rubydoc.info/gems/social_stream-base/frames) is properly installed, otherwise, you must install it following this [instructions](http://rubydoc.info/gems/social_stream-base/frames).  


## Installation

Add to your Gemfile:  
`gem 'social_stream-presence'`

Then run:  
`bundle update`

Run the following command that will copy migrations and initializer files:     
`rails g social_stream:presence:install`  

And don’t forget to migrate your database:  
`rake db:migrate`



## Initializer  
You can find the Social Stream Presence initializer at `yourApp/config/initializers/social_stream_presence.rb`  


1. Main Parameters

```
#Configures XMPP Server Domain
  config.domain = "localhost"
  #Configures Bosh Service Path
  #config.bosh_service = "http://xmpp-proxy/http-bind"
  #Configures Authentication Method: "cookie" or "password"
  config.auth_method = "cookie"
  #Configures XMPP Server Password
  config.xmpp_server_password = "password"
  #Remote or local mode
  config.remote_xmpp_server = false
  #Scripts path to execute ejabberd scripts: local or remote
  config.scripts_path = "/scripts_path"
  #False to disable Social Stream Presence
  #config.enable = false
```
  
In `config.domain` we must put our xmpp server domain (for example _social-stream-node.com_).  
  
`config.bosh_service` default value is  `http://root_url/http-bind/` , which should be valid for local mode. For remote mode you must replace root_url by the correct xmpp server domain.  
  
By default, the authentication method is by encrypted cookie, but we can change it to allow users login with its password (`config.auth_method = "password"`). This setting only affects the authentication performed from the browser, access from external xmpp clients is always perform using username and password.  
  
In `config.xmpp_server_password` we must put the same password as we generate in the 3.4 step <a href="#xmpp_password"> Xmpp Server password </a> .  
  
We also need to specify the full path to the script files: `config.scripts_path = "/scripts_path"` , for remote mode we specify the full path where are located the scripts in the xmpp server host.   
  
As mentioned above, we must specify if the Social Stream Presence gem is going to work in local mode (with XMPP and Rails Server hosted in the same server):  
`config.remote_xmpp_server = false`  
or if it will work in remote mode:  
`config.remote_xmpp_server = true`  
In that case, we must specify the settings for the remote access too.  


&nbsp;&nbsp;2. Remote mode  
  
The remote access must be provided by SSH, with authentication by user and password or by user and key.    
If we comment this line `config.ssh_password` , the authentication will performed by user and key automatically.  
To allow SSH authentication with key instead of password you must include the user's public key into the ssh/authorized_keys list of the xmpp server. This [guide](http://www.thegeekstuff.com/2008/11/3-steps-to-perform-ssh-login-without-password-using-ssh-keygen-ssh-copy-id/) could help you.  

```
  #Parameters for remote mode
  #SSH Login
  #config.ssh_domain = "domain"
  #config.ssh_user = "login"
  #Comment to allow SSH authentication with key instead of password
  #config.ssh_password= "password"
```
  
Remember that `config.ssh_user` is the user who will executed the scripts in the xmpp server host, so, check and verify that this user have permissions to execute the scripts and write in the corresponding logs.
If you have any issues, read again the 4 step <a href="#permissions"> Set Up File Permissions </a> could help.  

&nbsp;    
  

##
# <a name="xmpp_server">Setting up the XMPP Server</a>
##  
  

## Install Ejabberd in UNIX

You must install the ejabberd packet for UNIX:

`sudo apt-get install ejabberd`  

If you want to work with the Social Stream Presence Ejabberd module to add new features or modify existing, you must install Ejabberd and Erlang/OTP from source, in this case this guide will help you: [Social Stream Presence Development Guide](https://github.com/ging/social_stream/wiki/Social-Stream-Presence-Development-Guide).  
If you want to run ejabberd in lived mode you must install ejabberd from the sources too. 


## Install ruby and rubygems

In order to execute the ruby scripts, we need to install ruby in the xmpp server, we also need install rubygems to install gems later. If you are going to work in local mode you probably can skip this step.  
  
`sudo apt-get install ruby-full`    
  
To [install rubygems this guide](http://docs.rubygems.org/read/chapter/3) will help you.  
  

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
We need to copy the scripts located in `social_stream/presence/ejabberd/ejabberd_scripts` to a folder of our choice (for example `/etc/ejabberd/ejabberd_scripts`), from now we will refer to this folder as **scripts_path**.  


## Set up Ejabberd

### &nbsp;1. Copy **ssconfig_example.cfg** from `social_stream/presence/ejabberd/conf/` to the ejabberd configuration files path: `/etc/ejabberd` by default, and rename it as **ssconfig.cfg** .  
  
    
### &nbsp;2. Edit the file **ejabberd.cfg** located in the ejabberd configuration files path.  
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
&nbsp;  

&nbsp;&nbsp;&nbsp;2.2. Define the domain served by ejabberd  
`{hosts, ["social-stream-node.com"]}.`
  
&nbsp;&nbsp;&nbsp;2.3. Authentication method  
We need to change the authentication method from internal (default option) to external, to allow ejabberd to authenticate using an external script. 
Comment this line `%%{auth_method, internal}.`  
And uncomment or add this line `{auth_method, external}.`  
We also need to specify the full path to the authentication script file, so, check that the authentication script located in `social_stream/presence/ejabberd/ejabberd_scripts/authentication_script` has been copied to the scripts path, and if not copy it.  
Specify the path: `{extauth_program, "/scripts_path/authentication_script"}.`  
Also we can specify the number of scripts that that will be operating simultaneously.  
For example to allow 3: `{extauth_instances, 3}.`  
Finally, this section of ejabberd.cfg should look something like this:

```
%%%.   ==============
%%%'   AUTHENTICATION

%%
%% auth_method: Method used to authenticate the users.
%% The default method is the internal.
%% If you want to use a different method,
%% comment this line and enable the correct ones.
%%
%%{auth_method, internal}.

%%
%% Authentication using external script
%% Make sure the script is executable by ejabberd.
%% Exauth Response Timeout is a extauth module constant and its value is 60 seconds.
%%
{auth_method, external}.
{extauth_program, "/scripts_path/authentication_script"}.
{extauth_instances, 3}.
```
&nbsp;   

&nbsp;&nbsp;&nbsp;2.4. Allow secure communication with [TLS](http://en.wikipedia.org/wiki/Transport_Layer_Security).  
To allow this feature you need to generate a SSL certificate, if you want to generate a simple self-signed certificate for ejabberd the following instructions will help you:  

&nbsp;&nbsp;&nbsp;2.4.1 Generate a simple self-signed certificate for ejabberd   
We will use **make-ssl-cert** :  
`apt-get install ssl-cert`  
The template is located in `/usr/share/ssl-cert/ssleay.cnf`, we modify it to add this line `days = 7000`, to generate a 20 years duration certificate.    
Finally we generate the certificate:  
`make-ssl-cert /usr/share/ssl-cert/ssleay.cnf /etc/ejabberd/ejabberdCertificate.pem`  

&nbsp;&nbsp;&nbsp;2.4.2 Enable TLS  
We need to specify the full path to the SSL certificate file and uncomment this line:  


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
			%%{certfile, "/path/to/ssl.pem"}, starttls,
			{certfile, "/etc/ejabberd/ejabberdCertificate.pem"}, starttls,

			{access, c2s},
			{shaper, c2s_shaper},
			{max_stanza_size, 65536}
		       ]},  
[...]
```
&nbsp;  

### &nbsp;&nbsp;3. Edit the file **ssconfig.cfg** that should be located in the ejabberd configuration files path.   
  
&nbsp;&nbsp;&nbsp;3.1 Specify the domain served by ejabberd  
`server_domain=social-stream-node.com`    

&nbsp;&nbsp;&nbsp;3.2 Specify the scripts path   
`scripts_path=/my_scripts_path`  

&nbsp;&nbsp;&nbsp;3.3 API routes: Specify the routes for the API methods, we must replace the `localhost` value with our own domain, if the gem is going to work in local mode (with XMPP and Rails Server hosted in the same server) the localhost value it's ok.  
Social Stream Presence allow two different user authentication methods: authentication by user and password (`auth_api=http://localhost/users/sign_in`), and authentication by encrypted cookie (`auth_by_cookie_api=http://localhost/api/me`), if we will use authentication by encrypted cookie we need also specify the cookie name used in the Social Stream rails application:  
`cookie_name=_rails_server_cookie`  

&nbsp;&nbsp;&nbsp;3.4 <a name="xmpp_password"> Xmpp Server password</a>   
In order to allow Ejabberd to call the API methods, we need to specify a password:    
`ejabberd_password=password`  
We can generate this password with the provided script `social_stream/presence/ejabberd/ejabberd_scripts/development_scripts/generate_random_password` passing the password's length as a parameter.


 
### &nbsp;&nbsp;4. <a name="permissions">Set Up File Permissions</a>  
The default installation of ejabberd via repository will create an user called `ejabberd`, and the ejabberd server always try to access and execute files with this user.  
We need to give permissions to the ejabberd user to read all the configuration files (ssconfig.cfg,...), to write in all logs (auth.log, scripts.log) and execute all the scripts located in the scripts path.  
If the gem is going to work in **local mode**, the rails application's user needs to get permissions too.  
If the gem is going to work in **remote mode** accesing xmpp server via SSH, the user used to login via SSH needs to get permissions.  
  
Before starting take a look at this scheme:  
  
[[/images/sspresence/permissions_scheme.jpg]]  
  
Emanagement script require to execute ejabberdctl commands with `sudo -u ejabberd` (where ejabberd is the xmpp server user), so, we need to do two more steps (for all users except ejabberd):  
  
&nbsp;&nbsp;&nbsp;4.1 Allow an user to execute sudo without password   
&nbsp;&nbsp;`sudo visudo`  
&nbsp;&nbsp;Add this line at the end (change “user” to your username):   
&nbsp;&nbsp;`user ALL = (ALL) NOPASSWD: ALL`  
  
For more control, we can replace `(ALL)` for `(ejabberd)` that ensures that the command only will be execute without password for _sudo -u ejabberd_.   
  
&nbsp;&nbsp;&nbsp;4.2 Allow users to use _sudo -u ejabberd_ on Emanagement  
Add the users (remember that it is not necessary to add the ejabberd user) allowed to execute emanegement commands as sudo in **ssconfig.cfg**:  

```
#Emanagement configuration
users_require_sudo=user1,user2,... 
```
  
 
### &nbsp;&nbsp;5. Logging  
Ejabberd stores its log in `/var/log/ejabberd/ejabberd.log` by default.  
We need to add two new files in this folder: **auth.log** and **scripts.log** where the authentication log and the scripts log will be stored respectively:    
`touch /var/log/ejabberd/auth.log`  
`touch /var/log/ejabberd/scripts.log`  
    
Don't forget to give permissions to ejabberd user to write in auth.log, and give permissions to write in scripts.log to anyone who can execute the scripts.  
  

##
# <a name="reverse_proxy">Setting up the Reverse Proxy</a>  
##  

We need to install (if we don't have one) and configure a reverse proxy, to redirect the [BOSH](http://xmpp.org/extensions/xep-0124.html) requests sended to the route /http-bind/ and port 80, to the appropriate ejabberd port.  
First, we must ensure that http-bind is active on ejabberd and its working fine.  
Check the ejabberd.cfg file and add the `http_bind` option if it isn't present at the **port 5280**.  
  
```
{listen,
 [
 [...]
{5280, ejabberd_http, [
			 captcha,
			 http_bind,
			 http_poll,
			 web_admin
			]}

 ]}.
```
  
If everything works fine, when you visit [http://social-stream-node.com:5280/http-bind/](http://social-stream-node.com:5280/http-bind/) you should see a page like this:  
  
[[/images/sspresence/mod_http_bind_ok.png]]  
If you get an error check if the ejabberd module http-bind (mod_http_bind) is included and enabled, and check if the ejabberd server is running, if isn't you can start it executing `sudo /etc/init.d/ejabberd start`.     
&nbsp;    

Finally, we have to configure the reverse proxy, there are several options of reverse proxies, in this guide we will explain how to running the reverse proxy with [Apache](http://www.apache.org/) and [Nginx](http://wiki.nginx.org/Main), but if you choose another option, the config should be very similar.  
  
1. Running the reverse proxy with Apache  
Edit the file /etc/apache2/sites-available/mySocialStreamRailsApp and add the following lines:  

```
<VirtualHost *:80>
  [...]
  ProxyRequests Off
  ProxyPass /http-bind/ http://127.0.0.1:5280/http-bind
  ProxyPassReverse /http-bind/ http://127.0.0.1:5280/http-bind
</VirtualHost>
```
  
&nbsp;   
&nbsp;&nbsp;&nbsp;&nbsp;2. Running the reverse proxy with Nginx  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Edit the file /etc/nginx/nginx.conf and add the following lines:  
  
```
http {
    [...]

    server {
	listen 8080;
	server_name localhost;

      location /http-bind {
	  proxy_buffering off;
	  tcp_nodelay on;
	  keepalive_timeout 55;
	  proxy_pass http://localhost:5280;
      }

    }
}
```

If everything works fine, when you visit [http://social-stream-node.com/http-bind/](http://social-stream-node.com/http-bind/) you should see again this page:  
  
[[/images/sspresence/mod_http_bind_ok2.png]]  
  
If you get an error check the proxy reverse and your firewall configuration.  
&nbsp;   
&nbsp;  

  
##
# <a name="working">Get it Up and Running</a>
##  

Start the Social Stream Rails Application if you haven't started yet:  
`rails server`  
  
Start the ejabberd server  
`sudo /etc/init.d/ejabberd start`  
  
Synchronize rosters (xmpp server buddy lists).  
We need to synchronize the Social Stream Rails Application database with Ejabberd database.  
`bundle exec rake presence:synchronize:rosters`

To keep the presence synchronize we need to run the **presence:synchronize:connections** rake task before each deployment, for example, if you use capistrano, add the following lines to deploy.rb file could help:

```ruby
before 'deploy:restart', 'deploy:synchronize_presence'

namespace(:deploy) do
  task :synchronize_presence do
    run "cd #{current_path} && bundle exec \\"rake presence:synchronize:connections RAILS_ENV=production\\""
  end
end
```
  
&nbsp;&nbsp;  

If everything works fine, after log in, you should see a chat widget in the home's page toolbar:  
  
[[/images/sspresence/chat1.png]]  
  
When another contact is logged in, you should see a box with his avatar in the chat widget:  
  
[[/images/sspresence/chatBox1.png]]  

Now we are ready to enjoy with all the features of Social Stream Presence!   

 [[/images/sspresence/chatBox4.png]]  
  
  

##
# <a name="troubles">Troubleshooting</a>
##
  
If you contact us [here](https://github.com/ging/social_stream/issues) we will be pleased to help you and answer your questions.  
  
We recommend this order to get Social Stream Presence up and running.  
  
To test the Ejabberd Xmpp Server individually, without the web application, we recommend connect with a external Xmpp client like Pidgin, this guide explain how to do it: [How to enable Social Stream Chat in external XMPP clients like Pidgin](https://github.com/ging/social_stream/wiki/How-to-enable-Social-Stream-Chat-in-external-XMPP-clients-like-Pidgin).   
  
When you integrate the web application, set the permissions carefully and verify that the users can run the scripts and they can write in the appropriate logs before continue.  
  
Read log files always help:  
Ejabberd crash? Read /var/log/ejabberd/ejabberd.log .    
Authentication issues? Read /var/log/ejabberd/auth.log .  
What scripts were executed? Read /var/log/ejabberd/scripts.log .  
If the logs are empty, scripts are not running or the user who execute them dont have permissions to write in the logs.  
  
If ejabberd crash on start, review ejabberd.cfg file and check if there isn't another ejabberd instance running.  
  

##
# <a name="other">Other configuration features</a>
##

* [Social Stream Presence Development Guide](https://github.com/ging/social_stream/wiki/Social-Stream-Presence-Development-Guide)
* [Emanagement guide](https://github.com/ging/social_stream/wiki/Emanagement-guide)
* [How to enable Social Stream Chat in external XMPP clients like Pidgin](https://github.com/ging/social_stream/wiki/How-to-enable-Social-Stream-Chat-in-external-XMPP-clients-like-Pidgin)
* [Config a Social Stream Presence XMPP Client using Xmpp4r](https://github.com/ging/social_stream/wiki/Config-a-Social-Stream-Presence-XMPP-Client-using-Xmpp4r) 





   
