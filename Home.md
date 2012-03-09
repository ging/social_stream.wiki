## Deployment

* [[How to deploy social stream to heroku]]
* [[How to configure oauth providers]]
* [[How to setup the search engine]]
* [[How to setup Resque/Redis for background processing]]
* [[How to configure email notifications]]
* [[How to customize notifications]]
* [[Getting Started With Social Stream Presence]]

### Build gems on Linux

You will need to install the following packages to build the gems on Linux

```bash
sudo apt-get install libxml2-dev libxslt-dev libmagickcore-dev libmagickwand-dev libmysqlclient-dev libsqlite3-dev imagemagick 
```

**NOTE:** 

* If you have linecache19 errors, you must to install libssl-dev package and reinstall or recompile ruby-X.X, after you try bundle.

* If you have zlib erros when try to install rails on rvm, you must to install zlib1g-dev package

* If you have errors with readline, you must to install:  libreadline-dev

```bash
sudo apt-get install libreadline-dev  zlib1g-dev libssl-dev
```


## Upgrade

[[About upgrading Social Stream]]

## Development

### Internal programming

* [[How to change controllers, models, views, assets, localizations...]]
* [[How to add new activity types]]
* [[Documents' paths]]
* [[How to start only one resque worker]]

#### Model

* [[Social Stream base Database schema]]
* [[Social Stream include features (documents & events) Database schema]]

#### Views

* A toolbar method is available to include the toolbar menu in your views. Check the documentation at [[http://rdoc.info/gems/social_stream-base/ToolbarHelper#toolbar-instance_method]]
* A location method is available to include the location the view is and the levels over it (Base > Messages > New Message, Base > Inbox, etc.). Check the documentation at [[http://rdoc.info/gems/social_stream-base/LocationHelper#location-instance_method]] 

#### Themes

* [[CSS Theme]]

### Social Stream API

* [[Social-Stream t API]]

## Other

* [[Screenshots | http://social-stream.dit.upm.es/?page_id=6]]
* [[Decentralized policy]]

#### Future Features
* [[Header | Header Reestructutre]]
* [[Events | VideoConferences Events]]
