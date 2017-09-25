# Notification Architecture

## Requirements:

1. In the configuration file : mailer_class name
2. A model that implements the Auth::Concerns::NotificationConcern
3. A model that implements the Auth::Concerns::NotificationResponseConcern
4. In the configuration file : notification class name
5. In the configuration file : notification_response class name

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
2. send_sms looks like this:

```
    def send_sms(resource)
        if self.sms_send_count < max_retry_count
	    self.sms_send_count+=1
	    create_notification_response(yield,"sms")
	    self.save
        end
    end
``` 
It checks if the sms_send_count is greater less than the max_retry_count(this can be overriden in your notification concern to suit your needs), and then calls __create_notification_response__.

create_notification_response looks like this:

```

def create_notification_response(response,type)
		notification_response = Auth.configuration.notification_response_class.constantize.new(notification_type: type, parent_notification_id: self.id.to_s)
		notification_response.add_response(response)
		notification_response.set_webhook_identifier
		notification_response.save
end

```

It checks the configuration for a notification response class, instantiates a new notification_response object, and then adds the #response to that notification response object.
The #response here is whatever the 'yield' block of the send_sms method returns.

```
notification.send_sms do 
   ## expected to return a string which is a valid json object.
   ## basically the yield , yields whatever is the return value of this block.
   ## if send_sms is not called with a block, then nil will be added to the notification response.
end
```
### Notification Response Object and Concern.

It is necessary to create a model that implements the notification_response concern. 
The function of this object is a way to keep track of the notifications sent, and acknowledge their send success or failure by means of webhooks.

The notification_response object has four attributes:

1. parent_notification_id : a string id of the parent notification
2. webhook_identifier: a string identifier with which this notification response can be tracked using 
3. responses: an array, to hold the string versions of json objects that constitute the responses from sending the notification
4. notification_type: a string that tells the type of notification , it can be 'sms','email','mobile' or 'desktop'

In the code block, above, notification_response.set_webhook_identifier is called to define an identifier that will be used to lookup this notification , when a webhook is triggered. This method should be overridden to extract the webhook identifier from the last notification response, or in any way that is deemed fit.

