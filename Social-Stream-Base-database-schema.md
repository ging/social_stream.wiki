Social Stream Base's database schema is made up of the following blocks:

* **Actors**: common table for any social entity, such as, users, groups, institutions. [Actor](http://rdoc.info/gems/social_stream-base/Actor)
* **Subjects (Actors subytpes)**: Social Stream Base provides two social entities: [User](http://rdoc.info/gems/social_stream-base/User) and [Group](http://rdoc.info/gems/social_stream-base/Group)
* **Social Network**: all the links between actors in the social network. [Contact](http://rdoc.info/gems/social_stream-base/Contact), [Relation](http://rdoc.info/gems/social_stream-base/Relation) and [Tie](http://rdoc.info/gems/social_stream-base/Tie)
* **Actor profile**: every social entity has a picture (Avatar) and profile attributes
* **Activity Object**: common table for all the content types that can be shared between actors.  [ActivityAction](http://rdoc.info/gems/social_stream-base/ActivityAction) gathers relationships between social entities and contents, such as who is the author, likes and watching. Besides, [ActivityProperty](http://rdoc.info/gems/social_stream-base/ActivityProperty) gathers relations between contents, such as threads.
* **Objects (Activity Object subtypes)**. Social Stream Base provides [Post](http://rdoc.info/gems/social_stream-base/Post) and [Comment](http://rdoc.info/gems/social_stream-base/Comment), besides **Actors**. Other Social Stream's components provide more. See [[Social Stream Database schema]].
* **Activities Timeline**: the log of activities that appears in home page and profile page. It is made up of [Activities](http://rdoc.info/gems/social_stream-base/Activity)
* **Visibility**: Controls who can see activities in the timeline, and contents
* **Mailboxer**: the [Mailboxer](https://github.com/ging/mailboxer) provides with support for notifications and private messages
* **acts-as-taggable-on**: the [acts-as-taggable-on](https://github.com/mbleigh/acts-as-taggable-on) gem provides with support for tagging content (Activity Objects)

[[images/schema/social_stream-base.png]]