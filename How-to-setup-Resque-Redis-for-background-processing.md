SocialStream uses Resque for background document processing (audio & video).

## Instaling redis in UNIX

You must install the Redis server packet for UNIX:

`sudo apt-get install redis-server`

## Installing Resque in SocialStream

This gem is installed by default when doing `bundle update` as it's included in social_stream-documents gemspec.

## Getting the last ffmpeg version

TODO


## Running resque workers

You must run a task with `rake workers:start` which creates 3 workers for '*' queue. You can customize it by adding some params `rake workers:start COUNT=X QUEUE=Y` creating X workers for Y queue. 

We must thank [Karmi](https://github.com/karmi) for this wonderful [code](https://gist.github.com/486161).



