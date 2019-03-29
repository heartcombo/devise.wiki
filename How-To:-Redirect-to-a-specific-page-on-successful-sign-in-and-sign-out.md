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
