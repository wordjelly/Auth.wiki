# Notification Architecture

## Requirements:

1. In the configuration file : mailer_class
2. A model that implements the Auth::Concerns::NotificationConcern

## Entry Point

The entry point for all notifications is a module in the __auth/lib__ directory called notify.rb
It has just one class method called send_notification(notification).
Here notification should be a model that implements the __Auth::Concerns::NotificationConcern__
So from any point in your app, you can directly call

```
Auth::Notify.send_notification(notification_instance)
```

Here the send_notification method, simply calls 
```
notification_instance.send_notification
```

After this the rest of the handling is done by the notification_concern.

1. __send_notification__ first calls send_to, which returns a hash, this hash contains the resources to which the notification should be sent. Normally while creating the notification object, the resources are already defined.
2. Next, for each resource in the resources obtained above, it tries to send the notification by email, sms, mobile and desktop.
3. For this , methods are provided in the notification concern, which return true of false for each of the above.
4. Described below is the method by which notifications are sent for each type of sending method, i.e email,sms, mobile and desktop

### Sms Notification

1. Calls send_sms_background, which normally will call send_sms directly. send_sms_background should be overridden in your notification object if you want to send the sms by a background job(basically call send_sms inside the background job.)
2. send_sms





## Flow of events for Sms Notification

