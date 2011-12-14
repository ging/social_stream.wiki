
&nbsp;     

##
# <a name="rest_api_install">Enabling Secure Access to the Social Stream Presence Rest Api</a>
##  

## Install OpenSSL Libraries

`sudo apt-get install openssl`  
  
`sudo apt-get install libopenssl-ruby`  


## Generating RSA Keys

If you execute the automatic installation with _secure access_ enabled, the RSA Keys have already been generated.  

Web Server Keys Path: `social_stream/presence/rsa_keys/`  
Xmpp Server Keys Path: `scripts_path/rsa_keys`  


Otherwise, you can generate it automatically executing the following rake task in the Web Server:  
 `rake presence:install:generate_RSA_keys`    



##
# <a name="rest_api_install">Social Stream Presence Rest Api Scheme</a>
##  

[[/images/sspresence/api_rest_security.jpg]]  
  
&nbsp;     
  
[[/images/sspresence/api_rest_security_2.jpg]] 

  
Hash function implementation:  

[[/images/sspresence/hashFunction2.png]] 