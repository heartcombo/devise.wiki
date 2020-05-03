The [TokenAuthenticatable strategy has been removed from Devise](https://github.com/plataformatec/devise/issues/2739) because it's [vulnerable to timing attacks](https://codahale.com/a-lesson-in-timing-attacks/). As a consequence, the examples in this page are out of date.

See [this gist by José Valim][gist] and some popular alternatives below.

  [gist]: https://gist.github.com/josevalim/fb706b1e933ef01e4fb6


## Examples

**Note**: these examples are out of date.

~~Here is a blog post with some quick code snippets and a link to a quick example app on github. https://web.archive.org/web/20120712095509/http://zyphdesignco.com/blog/simple-auth-token-example-with-devise~~

~~And here is another blog post with a detailed example: http://matteomelani.wordpress.com/2011/10/17/authentication-for-mobile-devices/~~


## Alternatives

- [Devise::JWT](https://github.com/waiting-for-dev/devise-jwt) - the only one with multiple token revocation strategies - whitelist, blacklist, none (just let it expire) and so forth
- [Devise Token Auth](https://github.com/lynndylanhurley/devise_token_auth)
- [Simple Token Authentication](https://github.com/gonzalo-bulnes/simple_token_authentication)
- [Tiddle](https://github.com/adamniedzielski/tiddle)
- [Devise::TokenAuthenticatable](https://github.com/baschtl/devise-token_authenticatable)
- [Devise Token Authenticatable](https://github.com/jplot/devise_token_authenticatable)
- Make sure to read [this gist by José Valim][gist] if you want to implement token authentication yourself.
