SocialStream supports the use of Sphinx as a search engine.

## Instaling sphinx in UNIX

You must install the Sphinx packet for UNIX:

`sudo apt-get install sphinxsearch`

In order to work without any problem make sure NOT to set `START=yes` in `/etc/default/sphinxsearch`. It should be `START=no`.

## Installing Sphinx gem "thinking-sphinx" in SocialStream

This gem is installed by default when doing `bundle update` as it's included in social_stream gemspec.

IMPORTANT: Right now we are waiting for a new version of thinking-sphinx to be released. To make the engine work properly meanwhile you should add to your Gemfile (before any social_stream requirement is done):

`gem 'thinking-sphinx', :git     => 'git://github.com/freelancing-god/thinking-sphinx.git', :branch  => 'rails3'`



## First time running Sphinx

The first time you want to use Sphinx you should rebuild all the index for you models for Sphinx to use them. This is achieved by typing `rake ts:rebuild`. If the server doesn't init just type `rake ts:start`.

## Using rake tasks

### Indexing elements

Use `rake ts:in` to begin the indexation.

### Rebuilding index structure

Use `rake ts:rebuild` if you have changed or added the `define_index` method for any of the models. This rebuilds everything. If you just need to index new elements use `rake ts:in`.

### Starting/Stopping Sphinx server

Use `rake ts:start` and `rake ts:stop` to start and stop the sphinx server.

## Setting up the cron job to index new items

TODO

## Sphinx settings

These settings are located in `config/sphinx.yml`, copied by social_stream install generator. 
TODO
