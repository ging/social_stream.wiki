##
## <a name="rest_api_install">Enabling Secure Access to the Social Stream Presence Rest Api</a>
##  

## Install OpenSSL Libraries  

In order to allow encryption and decryption features we need to install the following libraries in **the Web Server and the Xmpp Server** :  

`sudo apt-get install openssl`  
  
`sudo apt-get install libopenssl-ruby`  


## Generating RSA Keys

If you execute the automatic installation with _secure access_ enabled, the RSA Keys have already been generated.  
  
Otherwise, you can generate it automatically executing the following rake task in the Web Server:  
`rake presence:install:generate_RSA_keys`    
&nbsp;    

Generated Folders and Files:  
&nbsp;    
Web Server Keys Path: `social_stream/presence/rsa_keys/`  
Xmpp Server Keys Path: `scripts_path/rsa_keys/`
```
WebServerKeysPath/web_rsa_key_public.pem
WebServerKeysPath/web_rsa_key_private.pem
WebServerKeysPath/xmpp_rsa_key_public.pem

XmppServerKeysPath/xmpp_rsa_key_public.pem 
XmppServerKeysPath/xmpp_rsa_key_private.pem 
XmppServerKeysPath/web_rsa_key_public.pem 
```

## In the Web Server: Change Social Stream Presence initializer:  

```
  #Uncomment to enable REST API Security
  config.secure_rest_api = true
```

## In the Xmpp Server: Change ssconfig.cfg  
```
#True to enable REST API Security
secure_rest_api=true
```
&nbsp;  


##
# <a name="rest_api_install">Social Stream Presence Rest Api Scheme</a>
##  

[[/images/sspresence/api_rest_security.jpg]]  
  
&nbsp;     
  
[[/images/sspresence/api_rest_security_2.jpg]] 

  
Hash function implementation:  

[[/images/sspresence/hashFunction2.png]] 