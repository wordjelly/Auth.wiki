## SmsOtp Concern

This concern is to be included in any model that also includes the Auth::Concerns::UserConcern
This concern defines some after_save callbacks and some methods.

### Methods

1.send_sms_otp 
2.verify_sms_otp


When implementing these methods in the user object, they are supposed to call other methods || perform the action required directly themselves.
In the delayed job pattern, these methods call an active_job , and inside the active job, the sms sending/verifying logic can be added.

The engine provides the job: __OtpJob__, and a module called __TwoFactorOtp__.
This module is used exclusively in the job.

TwoFactorOtp only works with Indian phone numbers, and you need to configure an api key for it, in the preinitializer of your app called :two_factor_api_key

