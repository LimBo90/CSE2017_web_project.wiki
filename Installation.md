###simple guide
Follow the steps below to install and use it:

1. `git clone https://github.com/LimBo90/CSE2017_web_project.git`
2. Run `bundle install` to install the necessary gems
3. Type `rake db:create:all` to create your databases
4. Type `rake db:migrate` to create database schema
5. To activate Mailer, add the gmail email and password in "config/application.yml" (if its not there make one with the same name) like:

`development:`

`GMAIL_USERNAME: 'your-gmail-email'`

`GMAIL_PASSWORD: 'your-password'`

6. Run `rails s` to begin server
7. Go to localhost:3000 and check if everything is working
