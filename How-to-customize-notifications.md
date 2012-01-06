At the moment there is no _kosher_ way of customizing what appears in notification messages. However, if you are willing to dig into the code, you can find the following:

* Notification subjects are created at the `notification_subject()` method in `base/app/models/activity.rb`. They use the locales under `base/config/locales/`
* Notification bodies live in `base/app/views/notifications/activities/*`