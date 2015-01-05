## NOTE

openid_connect gem is based on rack-oauth2 gem.
The way to obtain access tokens is basically following [rack-oauth2 style](https://github.com/nov/rack-oauth2/wiki/Client-Obtain-Token).

Only differences between `Rack::OAuth2::Client` and `OpenIDConnect::Client` are

* `OpenIDConnect::Client#authorization_uri` automatically adds `openid` scope if it's not given
* `OpenIDConnect::Client#access_token!` returns `OpenIDConnect::AccessToken` instance, instead of `Rack::OAuth2::AccessToken::Bearer`