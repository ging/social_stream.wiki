Social Stream Presence uses [OpenTok](http://www.tokbox.com/opentok/api) to provide videoconference support. Setting up this service is incredibly easy.  
 
1. Get your OpenTok api key  
Follow this instructions: [Get an OpenTok APIKey](http://www.tokbox.com/opentok/api/documentation/gettingstarted#getAPIKey).  
  
After submit the form you will receive a email like this:   

```
TokBox
Hi,
This key is yours for developing with the OpenTok API:

API key: "your OpenTok API key"
API secret: "your OpenTok API secret"
```
  
&nbsp;  
&nbsp;&nbsp;2. Update the initializer.  
You can find the Social Stream Presence initializer at `yourApp/config/initializers/social_stream_presence.rb`.  
You only need to fill two params with the keys mentioned above:   

```
  #OpenTok settings (Only for videochat)
  #Replace with your OpenTok API key.
  #config.opentok_api_key = ""
  #Replace with your OpenTok API secret.
  #config.opentok_api_secret = ""
```
  
Since you specify an OpenTok api key, automatically, a new icon will be displayed in the chat windows to start the videoconference.   
  
&nbsp;   

&nbsp;&nbsp;3. [Get access to OpenTok production environment](http://www.tokbox.com/opentok/api/tools/js/launch).  
Finally you need to submit [this](http://www.tokbox.com/opentok/api/tools/js/launch) form.  
That's all!  
&nbsp;   
  
[[http://social-stream.dit.upm.es/wp-content/uploads/2012/02/ss-presence-rocks.png]]   