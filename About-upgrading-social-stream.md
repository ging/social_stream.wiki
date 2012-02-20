Social Stream follows the versioning scheme of most ruby gems: **mayor**.**minor**.**patch**. For example: version "0.14.3" has "mayor 0", "minor 14", and "patch 3". When do we increase version numbers?

* **Patch number** is increased when the next version can be installed safely. Just update you Gemfile, `bundle update` and ship it! Nothing will be broken.
* **Minor number** is increased when something is required to be done with the final application in order to upgrade. This probably means a new migration in any of the components of Social Stream (which, of course, follow the same versioning scheme). `rake social_stream:migrations:update` will copy missing migrations to your application. These upgrade requirements are always blogged at [Social Stream's webpage](http://social-stream.dit.upm.es/)
* **Mayor number** is increased when we reach very significant milestones. The first of them is building a complete teacher-oriented social network for the EU founded [GLOBAL excursion project](http://www.globalexcursion-project.eu/)

