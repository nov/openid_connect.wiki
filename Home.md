## as OpenID ConnectClient

### Basic Features

* [[Setup Pre-Registered Client|Client-Init]]
* [[Obtain Access Token|Client-Obtain-Token]]
* [[Access to Protected Resource|Client-Access-Resource]]

### Advanced Features

* [[Discovery|Client-Discovery]]
* [[Dynamic Client Registration|Client-Registration]]

## as OpenID Connect Server

will write someday..

## Debugging

Call `OpenIDConnect.debug!`, then you'll see all HTTP requests after that line in the log.

In Rails, you'll need to set `OpenIDConnect.logger = Rails.logger`.

```ruby
OpenIDConnect.debug!
OpenIDConnect.logger = Rails.logger
```

Since openid_connect gem uses its sub-protocol gems for some of its features, you might need to setup `logger` to rack-oauth2, webfinger and swd gems too.

```ruby
Rack::OAuth2.logger = Rails.logger
WebFinger.logger = Rails.logger
SWD.logger = Rails.logger
```