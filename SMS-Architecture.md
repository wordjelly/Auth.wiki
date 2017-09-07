## SmsOtp Concern

This concern is to be included in any model that also includes the Auth::Concerns::UserConcern
This concern defines some after_save callbacks and some methods.

### Methods

1.send_sms_otp
2.verify_sms_otp
3.send_transactional_sms

When implementing these methods in the user object, they are supposed to call other methods || perform the action required directly themselves.
In the delayed job pattern, these methods call an active_job , and inside the active job, based on the job type, methods are called on the user object, that actually do the act of sending/verifying sms.
The methods called on the user object, inside the active job, should be provided by a module of your defining.

The engine provides the job: __OtpJob__, and a module called __TwoFactorOtp__.
The module must be included into the user object, if you want to use the OtpJob.
TwoFactorOtp only works with Indian phone numbers, and you need to configure an api key for it, in the preinitializer of your app called :two_factor_api_key

If you use your own module, then it will be better to also use your own activejob.
If creating your own module, ensure that it follows the same pattern as the TwoFactorModule vis-a-vis setting of a resource as confirmed, etc. 
