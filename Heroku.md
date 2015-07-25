This application is meant to be dropped onto Heroku out-of-the-box. A few things must be set up in order for everything to work though.


### Add-ons

#### Database

Standard PG offering from Heroku here. No custom configuration or changes in the application to worry about if you prefer MySQL (just need a different add-on).

#### Error Tracking

We are using [Airbrake.io](https://elements.heroku.com/addons/airbrake) for bug reporting / tracking. If you want to use something different, you can remove `config/initializers/airbrake.rb` and `gem 'airbrake'` from the `Gemfile`.

#### Sending Mail Notifications

We are using [SendGrid](https://elements.heroku.com/addons/sendgrid) as our default for outbound emails. You can change this and only have to deal with changing your `config/environment/production.rb` ActionMailer settings.