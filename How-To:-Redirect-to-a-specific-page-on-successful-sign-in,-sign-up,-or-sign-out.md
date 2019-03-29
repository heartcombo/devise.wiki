_This page is about redirecting to a **specific** page. For redirecting to the **current** page, see [How To: Redirect back to current page after sign in, sign out, sign up, update](https://github.com/plataformatec/devise/wiki/How-To:-Redirect-back-to-current-page-after-sign-in,-sign-out,-sign-up,-update)_

## Example 1

Add this to your ApplicationController

```ruby
class ApplicationController < ActionController::Base
  
  protected

  def after_sign_in_path_for(resource)
    # return the path based on resource
  end

  def after_sign_out_path_for(resource)
    # return the path based on resource
  end


end
```

## Example 2

You can override the default behaviour by creating an `after_sign_in_path_for` [[RDoc](http://rubydoc.info/github/plataformatec/devise/master/Devise/Controllers/Helpers:after_sign_in_path_for)] method in your ApplicationController and have it return the path for the page you want:

```ruby
def after_sign_in_path_for(resource)
  current_user_path
end
```

There exists a similar method for sign out; `after_sign_out_path_for` [[RDoc](http://rubydoc.info/github/plataformatec/devise/master/Devise/Controllers/Helpers:after_sign_out_path_for)]

### Keeping user on the same page after signing out

```ruby
def after_sign_out_path_for(resource_or_scope)
  request.referrer
end
```

### Note:
Some versions of Devise may have issues with properly redirecting after signing in ([See Issue 4742](https://github.com/plataformatec/devise/issues/4742)). Upgrade to the latest version while troubleshooting to help with isolating the issue.

## Example 3

Devise will by default redirect to the root_path. However, if you defined a `user_root_path` for your user model (`admin_root_path` for an admin model and so on), Devise will use it instead:

```ruby
match '/welcome' => "welcome#index", as: :user_root

Using  Rails 4
get '/welcome' => "welcome#index", as: :user_root
```

If you want more fine grained control, you can simply override `after_sign_in_path_for`:

```ruby
def after_sign_in_path_for(resource)
  stored_location_for(resource) || welcome_path
end
```
To make the above work, the root path obviously needs to be publicly visible!

If what you really want is to change the way `/` redirects for logged-in vs. unauthenticated users, you can use the `authenticated` route helper:

```ruby
  authenticated :user do
    root to: 'welcome#index', as: :authenticated_root
  end

  root to: 'landing#index'
```

#### Route Naming Note
As of Rails 4+, two routes with the same **name** will raise an exception at app load time. In the above example, it is important to note that the two routes respond to the same URL but they have two different route names (`authenticated_root_path` and `root_path`).

### After signing out

This works a lot like the above, except you use the method:

```ruby
def after_sign_out_path_for(resource_or_scope)
  # logic here
end
```

## Example 4

Imagine we have the following devise user `User`.

### Setting up the controller for sign in

```ruby
# app/controllers/application_controller.rb

class ApplicationController < ActionController::Base
  after_filter :store_action
  
  def store_action
    return unless request.get? 
    if (request.path != "/users/sign_in" &&
        request.path != "/users/sign_up" &&
        request.path != "/users/password/new" &&
        request.path != "/users/password/edit" &&
        request.path != "/users/confirmation" &&
        request.path != "/users/sign_out" &&
        !request.xhr?) # don't store ajax calls
      store_location_for(:user, request.fullpath)
    end
  end
end
```

The stored location is used by the [after_sign_in_path_for](https://github.com/plataformatec/devise/blob/master/lib/devise/controllers/helpers.rb#L213) helper. By setting it the helper will use it.

In this case the user will be redirected to the last viewed page before he is authenticated. You can replace `request.fullpath` by anything you want.

### Setting up the controller for sign out

```ruby
# app/controllers/application_controller.rb

class ApplicationController < ActionController::Base
  def after_sign_out_path_for(resource_or_scope)
    whatever_path
  end
end
```

For [logout](https://github.com/plataformatec/devise/blob/master/lib/devise/controllers/helpers.rb#L243) it doesn't work the same way as login. So replace `whatever_path` by any path you want to redirect the user after logout.

## Example 5

### 1. Make a new controller "registrations_controller.rb" and customize the appropriate method:

```ruby
class RegistrationsController < Devise::RegistrationsController
  protected

  def after_sign_up_path_for(resource)
    '/an/example/path' # Or :prefix_to_your_route
  end
end
```

If the account that is registered is confirmable and not active yet, you have to override after_inactive_sign_up_path_for method.

```ruby
class RegistrationsController < Devise::RegistrationsController
  protected

  def after_inactive_sign_up_path_for(resource)
    '/an/example/path' # Or :prefix_to_your_route
  end
end
```

You can see the whole lists of methods to customize on Devise source:

https://github.com/plataformatec/devise/blob/master/app/controllers/devise/registrations_controller.rb

## Example 6

You can override the default behaviour by creating an `after_sign_in_path_for` [[RDoc](http://rubydoc.info/github/plataformatec/devise/master/Devise/Controllers/Helpers:after_sign_in_path_for)] method in your `ApplicationController` and have it return the path for the page you want:

```ruby
def after_sign_in_path_for(resource_or_scope)
 current_user
end
```

There exists a similar method for sign out; `after_sign_out_path_for` [[RDoc](http://rubydoc.info/github/plataformatec/devise/master/Devise/Controllers/Helpers:after_sign_out_path_for)]

### Keeping user on the same page after signing out

```ruby
def after_sign_out_path_for(resource_or_scope)
  URI.parse(request.referer).path if request.referer
end
```

### After sign up
You need to overwrite this method in your own **RegistrationsController**

```ruby
def after_sign_up_path_for(resource)
  after_sign_in_path_for(resource)
end
```

If the **Confirmed** module is enabled, the method `after_inactive_sign_up_path_for` should be redefined:

```ruby
def after_inactive_sign_up_path_for(resource)
  welcome_index_path
end
```