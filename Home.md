## Installation
Installing edge Social Stream locally on SQlite.
https://github.com/ging/social_stream/wiki/Install-Edge-Social-Stream-(2.0.0)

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
sudo apt-get install libxml2-dev libxslt-dev libmagickcore-dev libmagickwand-dev libmysqlclient-dev libsqlite3-dev imagemagick libsndfile1-dev
```

**NOTE:** 

* If you have linecache19 errors, you must to install libssl-dev package and reinstall or recompile ruby-X.X, after you try bundle.

* If you have zlib erros when try to install rails on rvm, you must to install zlib1g-dev package

* If you have errors with readline, you must to install:  libreadline-dev

```bash
sudo apt-get install libreadline-dev  zlib1g-dev libssl-dev
```


## Upgrade

* [[About upgrading Social Stream]]
* [[Upgrading to Social Stream 2.0]]


## Development

### Internal programming

* [[How to change controllers, models, views, assets and locales]]
* [[How to add new activity objects]]
* [[Documents' paths]]
* [[How to start only one resque worker]]

#### Model

* [[Social Stream Base Database schema]]
* [[Social Stream Database schema]] include full-features (documents, events and chat)
* [[How to integrate with an existing database schema]]

#### Views

* [[How to customize the toolbar, sidebar and location]]


#### Themes

* [[CSS Theme]]

### Social Stream API

* [[Social-Stream's API]]

## Other

* [[Screenshots | http://social-stream.dit.upm.es/?page_id=6]]
* [[Decentralized policy]]