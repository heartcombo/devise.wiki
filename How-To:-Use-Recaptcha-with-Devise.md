To add Google's ReCaptcha to your site:

## Install ReCaptcha gem

Please see [ReCaptcha gem](https://github.com/ambethia/recaptcha) for installation details and API key setup.

Some of the available options for `#verify_recaptcha` can be found [here](https://github.com/ambethia/recaptcha#verify_recaptcha).

## Add ReCaptcha to views

Add `<%= recaptcha_tags %>` to the forms you want to protect and show recaptcha error. 

Example for a page `app/views/devise/registrations/new.html.erb`

```ruby
<%= flash[:recaptcha_error] %>
<%= recaptcha_tags %>
```

For details on how to edit devise views see [configuring-views](https://github.com/plataformatec/devise#configuring-views).

## Add ReCaptcha verification in controllers

Include a `prepend_before_action` for any action you want to secure:

### Devise::RegistrationsController

To add ReCaptcha in registration page, create a 'app/controllers/registrations_controller.rb` or 
generate registrations controller using `rails g devise:controllers users -c=registrations `

```ruby
class RegistrationsController < Devise::RegistrationsController
  prepend_before_action :check_captcha, only: [:create] # Change this to be any actions you want to protect.

  private
    def check_captcha
      unless verify_recaptcha
        self.resource = resource_class.new sign_up_params
        resource.validate # Look for any other validation errors besides Recaptcha
        set_minimum_password_length
        respond_with_navigational(resource) { render :new }
      end 
    end
end
```

and configure devise for using your controller changing `config/routes.rb`

``` ruby
devise_for :users, controllers: { ... , registrations: "registrations", ... }
```

### Devise::SessionsController

To add ReCaptcha in login page, create a 'app/controllers/sessions_controller.rb` or 
generate sessions controller using `rails g devise:controllers users -c=sessions `

```ruby
class SessionsController < Devise::SessionsController
  prepend_before_action :check_captcha, only: [:create] # Change this to be any actions you want to protect.

  private
    def check_captcha
      unless verify_recaptcha
        self.resource = resource_class.new sign_in_params
        respond_with_navigational(resource) { render :new }
      end 
    end
end
```

and configure devise for using your controller changing `config/routes.rb`

``` ruby
devise_for :users, controllers: { ... , sessions: "sessions", ... }
```

### Devise::PasswordsController

To add ReCaptcha in password reset page, , create a `app/controllers/passwords_controller.rb` or 
generate passwords controller using `rails g devise:controllers users -c=passwords `

```ruby
class PasswordsController < Devise::PasswordsController
  prepend_before_action :check_captcha, only: [:create]

  private

  def check_captcha
    unless verify_recaptcha
      self.resource = resource_class.new
      respond_with_navigational(resource) { render :new }
    end
  end
end
```

and configure devise for using your controller changing `config/routes.rb`

``` ruby
devise_for :users, controllers: { ... , passwords: "passwords", ... }
```

### Notes

Follow these instructions also if you are using **devise generated controller** (rails g devise:controller [scope]). In this case the route to use in devise_for is `registrations: "user/registrations"` and 
`passwords: "user/passwords"`
