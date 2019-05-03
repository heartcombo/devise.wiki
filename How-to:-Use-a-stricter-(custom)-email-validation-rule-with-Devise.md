Note: This approach has been used with Devise 4.5.0 under Rails 5.0.7.2, YMMV.

Email validation in a production apps is challenging because the RFC is complex, and in the real world different email sub-systems differ in their adherence to the RFC spec. It is not uncommon for a "valid" email to be rejected by a system that may validate email addresses with a too-narrow subset of rules.   

The Devise email validator is intentionally relaxed to reduce the likelihood of rejecting a valid email, but, as a result, may permit users to register with an email address that is not deliverable. One specific example is `someone@example.co,`. Whether or not that address is valid according to the RFC, it clearly cannot be delivered. (And since the comma key is next to the "m" key on most keyboards, it's not that hard for a user to type ".co," instead of ".com")

Rails permits multiple validators, so it is quite simple to add your own email validator, and no change to Devise is necessary (as long as you want Devise's built-in validator to also be applied). You'll get the union of the two validators, eg, an email has to pass both validators. If your validator is "more strict" than Devise's validator (as in this example), your app will have the benefit of the stricter validation automatically.


If your goal is to supplement, but not replace, the Devise email validation, the approach is simpler:

Add to your User model:

```ruby
validates :email, format: { with: URI::MailTo::EMAIL_REGEXP }
```

Be sure to restart your server

