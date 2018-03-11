Instead of using the confirmable module (to allow users to activate their own accounts), you may want to require an admin or moderator to activate new accounts.

## Model changes

Create a migration as follows (in this case, I'm assuming the model is called User):

```sh
  $ rails g migration add_approved_to_user approved:boolean
```

```ruby
class AddApprovedToUser < ActiveRecord::Migration
  def self.up
    add_column :users, :approved, :boolean, :default => false, :null => false
    add_index  :users, :approved
  end

  def self.down
    remove_index  :users, :approved
    remove_column :users, :approved
  end
end
```

~~Note: You may want to add approved to your 'attr_accessible' in your user model so that you can do bulk assignment when creating new users.~~ This is deprecated, and incorrect for Rails 4. Use [Strong Parameters](http://edgeapi.rubyonrails.org/classes/ActionController/StrongParameters.html) instead.

WARNING: Adding 'approved' as whitelisted parameter in strong params could allow any user to approve itself by adding an input tag in the registrations form. Take actions to manage.

Then, override the following methods in your model (User.rb):

```ruby
  def active_for_authentication? 
    super && approved? 
  end 
  
  def inactive_message 
    if !approved? 
      :not_approved 
    else 
      super # Use whatever other message 
    end 
  end
```

You will need to create an entry for `:not_approved` and `:signed_up_but_not_approved` in the i18n file, located at `config/locales/devise.##.yml`:

```ruby
  devise:
    registrations:
      user:
        signed_up_but_not_approved: 'You have signed up successfully but your account has not been approved by your administrator yet'
    failure:
      not_approved: 'Your account has not been approved by your administrator yet.'
```

## Controllers and Views

You'll want to create a controller method that is admin-accessible only, that lists the unapproved users and provides a simple way to approve them.

I added a simple link in my index.html.erb page to filter the results to show 'Users awaiting approval'

```haml
    <table">
    <% @users.each do |user| %>
      <tr>
        <td><%= user.email %>
        <td><%= user.approved %>
        <td><%= link_to "Edit", edit_user_path(user) %>
      </tr>
    <% end %>
    </table>
```

Then in my users controller I have this:

```ruby
  def index
    if params[:approved] == "false"
      @users = User.where(approved: false)
    else
      @users = User.all
    end
  end
```
## Email Notifications

Create a new mailer (I used AdminMailer for this example):

```sh
  $ rails g mailer AdminMailer
```

Modify mailer configuration file (app/mailers/admin_mailer.rb):

```ruby
class AdminMailer < Devise::Mailer
    default from: 'from@example.com'
    layout 'mailer'

    def new_user_waiting_for_approval(email)
      @email = email
      mail(to: 'admin@email.com', subject: 'New User Awaiting Admin Approval')
    end
  end
```

Add to `app/models/user.rb`

```ruby
  after_create :send_admin_mail
  def send_admin_mail
    AdminMailer.new_user_waiting_for_approval(email).deliver
  end
```

You will also need to create a new mailer template under 'views/admin_mailer/new_user_waiting_for_approval.erb'

```haml
  <p><%= @email %> has registered to join your site!</p>
  <p>An admin can approve this registration by visitimg the website and editing the user</p>
```

For more details how to send email, see [ActionMailer](http://guides.rubyonrails.org/action_mailer_basics.html)

## Reset password instructions

In the model (app/model/user.rb):

```ruby
  def self.send_reset_password_instructions(attributes={})
    recoverable = find_or_initialize_with_errors(reset_password_keys, attributes, :not_found)
    if !recoverable.approved?
      recoverable.errors[:base] << I18n.t("devise.failure.not_approved")
    elsif recoverable.persisted?
      recoverable.send_reset_password_instructions
    end
    recoverable
  end
```