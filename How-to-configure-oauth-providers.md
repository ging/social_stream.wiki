## Configuration

Register your node in the provider:

for FACEBOOK visit: [[http://developers.facebook.com/setup/]]

for TWITTER visit: [[http://dev.twitter.com/]]

for LINKED IN visit: [[http://developer.linkedin.com/index.jspa]]

After the registration you should have an OAUTH ID/SECRET.

***

## Copy & Paste

Once you have them edit lib/generators/social_stream/install_generator.rb and inside the method **devise_initializer_config** search:

`config.omniauth :facebook, \"APP_ID_GOES_HERE\",\"APP_SECRET_GOES_HERE\"`

