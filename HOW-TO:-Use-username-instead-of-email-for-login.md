# Work in progress - not complete yet -  HOW TO: Use username instead of email for login 

The following instructions are tested with rails 4.2.6 and devise 4.0.0

## Regular Devise setup

### Install devise

Add the following line to the Gemfile

Before we can add devise, we need to have a rails application with a root path that points to a page created by us. The standard homepage that is provided by rails when you start should not be used.

First add devise to the Gemfile
    gem 'devise'

And then do

    $ bundle install
    $ bundle exec rails generate devise:install

### Generating the Model
Now we are ready to create the model used by devise to store user details needed for authentication. Let's call our model 'user'

    $ bundle exec rails generate devise:user

This will generate the 'user' model with attributes including email and password. Since we are going to use 'username' instead of email, we will need to add 'username' to our model. But first lets get the default setup to work before customizing it.

### Adding Authentication to controllers
   
Every controller should check for authentication before allowing access. So we can add the code for this in the application controller 
    before_action :authenticate_user!

Now you should be able to test it. If you now start your server and try to access your root path you will see a login screen.

       <p class="notice"><%= notice %></p>
       <p class="alert"><%= alert %></p>

config.assets.initialize_on_precompile = false


## Using username instead of email

First we need to add the 'username' attribute to the Model

    rails generate migration add_username_to_users username:string:uniq

Then we need to tell devise that we want to use username as the 'authentication key'
Open the devise.rb filein the config/initializers/ folder. You will find the following line which is commented out

    #config.authentication_keys = [:email]

As that line is commented out, at the moment no Authentication_keys are specified. Which means email will be used as the default. But if we need to specify anything other than the email, we need to specify this in the file. Since we are going to use the username, we have to uncomment the above line and replace :email with :username as shown below.

    config.authentication_keys = [:username]





