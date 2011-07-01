# CREATE & MANAGE NEW ACTIVITY TYPES

***

## FOR ADMINS:
Social Stream allows admins to load different modules that will grant the users with new types of activities. To do that you need to be using the gem that provides the module (for instance social_stream-documents) (see docs for each gem) and then add the name of the new activity to the SocialStream.activity_forms array.

The initializer for this array can be found here: [[https://github.com/ging/social_stream-base/blob/master/lib/social_stream-base.rb#L67]].

To include the social_stream-documents module, should look like this:

'@@activity_forms[:post,:document]'

***

## FOR DEVELOPERS: