Basically you might want a standard user controller so the admin can edit and add users.  Doing that in a straightforward way doesn't work.  Devise creates routes inside the gem that are not explicit in routes.rb that interfere. You can see them with rake routes though.

There is another article with this title.  Unfortunately it doesn't work.  I tried it and still got password missing validation errors, even using the exact code in that other article. I also got other funky errors coming from  the hidden Devise model validations.Various examples and instructions found through Google also didn'work.  Some are very dense and it's difficult to see what the author's intention is.  Some go back to 2012.

What follows is an **end-run around Rails and around Devise**.  So it's not very Railsy.   And not Devisey at all.

I would love to see a Devise config option because it's not a rare requirement.

What I did was create a new action in the controller and a new route for it, and connect the links on my views that normally connect to create to now call my route and action.

But that wasn't enough.  Because Devise is listening and will grab any add you try to do and validate it through it's own code.  So instead I just add the new user record with a sql insert.

Add these routes
    
    post 'savenew', to: 'users#savenew'

Add this action to the user controller.  Note that connect.quote prevents sql injection; sanitize itself just calls quote.

    def savenew
      sql = "insert into users (name,email, created_at,updated_at) values( 
            #{ActiveRecord::Base.connection.quote(user_params[:name])}, 
            #{ActiveRecord::Base.connection.quote(user_params[:email])},now(), now())"
      ActiveRecord::Base.connection.execute(sql)
      redirect_to action: 'index'
    end


View:  change the form_for so that submit will go to the new route and action, not the default Rails one.
new.html.erb

    <%= form_for User, :url => {:action => "savenew"} do |f| %>
