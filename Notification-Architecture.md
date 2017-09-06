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
notification_instance.send
```

After this the rest of the handling is done by the notification_concern.
Notification_concern determines which resources the notification should be sent to in the __send_to__ method, and  then calls the respective methods on those resource objects. The resource must implement the __Auth::Concerns::UserConcern__

Inside the UserConcern, there are individual methods:
1. send_email : This will call the __notification__ method on the mailer_class defined in the configuration.
