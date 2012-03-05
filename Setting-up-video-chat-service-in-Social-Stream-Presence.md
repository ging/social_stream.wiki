Social Stream Presence uses [OpenTok](http://www.tokbox.com/opentok/api) to provide videoconference support.  
 
1. Get your OpenTok api key  
Follow this instructions: [Get an OpenTok APIKey](http://www.tokbox.com/opentok/api/documentation/gettingstarted#getAPIKey).  
  

2. Update the initializer.  
You can find the Social Stream Presence initializer at `yourApp/config/initializers/social_stream_presence.rb`.  
You only need to add two new fields:   

```
  #OpenTok settings (Only for videochat)
  #Replace with your OpenTok API key.
  #config.opentok_api_key = ""
  #Replace with your OpenTok API secret.
  #config.opentok_api_secret = ""
```
  
Since you specify an OpenTok api key, automatically, a new icon will be displayed in the chat windows to start the videoconference.   
  
&nbsp;   
  
[[http://social-stream.dit.upm.es/wp-content/uploads/2012/02/ss-presence-rocks.png]]   