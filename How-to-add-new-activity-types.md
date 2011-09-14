Social Stream allows developers to write and load different modules that will grant the users with new types of activities.

## Activity types already available

There are already gems that add new activity types to `social_stream-base` (for instance `social_stream-documents`) See docs for each gem and then add the name of the new activity to the `SocialStream.activity_forms` array.

The initializer for this array can be found here: https://github.com/ging/social_stream-base/blob/master/lib/social_stream-base.rb#L67 and should be copied to the `config/initializers/social_stream.rb` in your application.

To include the `social_stream-documents` file upload activity, should look like this:

    config.activity_forms = [:post, :document]


## Creating new activity types

For adding new features on social_stream with diferent activities, remember:

All activies' models should `include SocialStream::Modules::Object`.

For automatic generation of message at wall with public level, it is necessary to add at least the `:_contact_id`.

If the activity is visible to a specific relation, `:_contact_id` and `:_relation_ids` parameters must be added.



