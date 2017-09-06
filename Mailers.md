## Premailer-rails(For css pre-processing)

premailer-rails is added as a gem into the daughter app. It does not seem to work if added as a gem into the engine itself.
No additional configuration is needed other than adding the gem to the Gemfile.


## MailGun configuration options

MailGun is just an adapter for action_mailer. It's configuration is specified in the development.rb file of the daughter app. It is not specific to the engine. The gem is also included in the daughter app's gems. Basically mailgun is totally decoupled from the engine. Its API key, and domain name are __not__ added to the preinitializer, but directly used in the development.rb file, because , the Auth.configuration is nil if referenced in the development.rb or any environment files. 

## Auth::Notifier

This is the default mailer used by the engine, for notifications. It uses the layout specified in the views/layouts/auth/mailer.html.erb. In this layout, the application.css file of the engine is included in the head. 
Without premailer-rails , none of the styling in any of the mailer view files, will apply. This is because the engine styles its views, using traditional html classes, and these can only be seen if premailer is enabled in the daughter app.

## ActionMailer and Sidekiq

If deliver_later is called, it defaults to using the 'inline' adapter. This adapter is the default active job adapter, and since action_mailer implements active_job by default, inline is the method used. In order to use sidekiq as the backend, it has to be added at the level of application.rb. Refer to the following link: [sidekiq-action-mailer](https://github.com/mperham/sidekiq/wiki/Active-Job#active-job-setup)