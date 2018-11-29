**Disclaimer**: I know very little about Devise et al - all I've done is hack at it - coming up with this to solve my own 'needs'. There may most probably be a hugely more elegant way of doing this - 

Say you have a `User` model that belongs_to an `Account` - and let's further pretend that you'd like to use separate mail layouts to each account <:o

First of all you will need to customize the `Devise::Mailer` something like this:

```
# app/mailers/custom_devise_mailer.rb
class CustomDeviseMailer < Devise::Mailer

end
```
Inside this you will have to add methods/def's for each mail that you'd like to 'decorate' with customized layouts - something on the order of this:

```
  def invitation_instructions(record, token, opts={})
    @layout = record.account.invitation_template
    super
  end
```

This will work - if your `user.respond_to? :account` (ie you have a `belongs_to :account` in your `user.rb`) - except it will not because you will need to change the `devise_mail` method.

So - add this method to the aforementioned `custom_devise_mailer.rb`:

```
  def devise_mail(record, action, opts={})
    initialize_from_record(record)
    mail(headers_for(action, opts)) do |format|
      format.html { render layout: @layout }
    end
  end

```

This addition has a side-effect of its own! Now you've lost the scoped views (I guess you started by running the suggested generator to customise the views with the added benefit of the mailer). This is all gone by now - so you have to add yet another method, like this:)

```
  def template_paths
    # byebug
    # template_path = _prefixes.dup
    # template_path.unshift "#{@devise_mapping.scoped_path}/mailer" if self.class.scoped_views?
    # template_path
    ["users/mailer"]
  end

```

I took the `template_path` method straight from `devise/lib/devise/mailers/helpers.rb` and when I _byebugged_ it I noticed that it did use the _last_ path (which is the devise/mailer) - so my quick-and-dirty was to scrap all that and only offer the one path that I was certain exists ;)