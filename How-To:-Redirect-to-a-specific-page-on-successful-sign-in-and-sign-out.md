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

## Keeping user on the same page after signing out

```ruby
def after_sign_out_path_for(resource_or_scope)
  request.referrer
end
```

## Note:
Some versions of Devise may have issues with properly redirecting after signing in ([See Issue 4742](https://github.com/plataformatec/devise/issues/4742)). Upgrade to the latest version while troubleshooting to help with isolating the issue.