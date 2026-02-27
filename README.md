# EvilProxy

[![CI](https://github.com/tnewaz84/evil-proxy/actions/workflows/ci.yml/badge.svg)](https://github.com/tnewaz84/evil-proxy/actions/workflows/ci.yml)
[![Gem Version](https://badge.fury.io/rb/evil-proxy.svg)](https://badge.fury.io/rb/evil-proxy)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A Ruby HTTP/HTTPS proxy with SSL MITM support to do :imp: things.

## Requirements

- Ruby >= 2.5.0
- OpenSSL

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'evil-proxy'
```

And then execute:

    $ bundle install

Or install it yourself as:

    $ gem install evil-proxy

## Usage

### MITMProxyServer

`MITMProxyServer` is a subclass of `HTTPProxyServer`, so it also has the callback and plugin system. This proxy embeds a mini CA that generates certificates on the fly. You may need to import the CA certificate (`./certs/CA/cacert.pem`) into your browser for transparent HTTPS interception.

```ruby
require 'evil-proxy'

proxy = EvilProxy::MITMProxyServer.new Port: 8080
proxy.start
```

Without importing the CA certificate:

```shell
$ https_proxy=http://localhost:8080 curl https://github.com
# =>
# curl: (60) SSL certificate problem: Invalid certificate chain
```

```shell
$ https_proxy=http://localhost:8080 curl https://github.com --insecure
# =>
# <!DOCTYPE html>
# <html lang="en" class="">
# ...
```

You can intercept and modify HTTPS traffic, including requests and responses.

### Basic Usage: Hooks

```ruby
require 'evil-proxy'

# EvilProxy::HTTPProxyServer is a subclass of WEBrick::HTTPProxyServer;
#   it takes the same parameters.
proxy = EvilProxy::HTTPProxyServer.new Port: 8080

proxy.before_request do |req|
  # Inspect or modify the request.
  # Unlike WEBrick::HTTPProxyServer, `req.body` is writable.
end

proxy.before_response do |req, res|
  # Inspect or modify the response.
  # `res.body` is also writable.
end

trap "INT"  do proxy.shutdown end
trap "TERM" do proxy.shutdown end

proxy.start
```

#### Available Hooks

- Lifecycle: `when_initialize`, `when_start`, `when_shutdown`
- Request/Response: `before_request`, `before_response`
- Per-method: `before_get`, `after_get`, `before_head`, `after_head`, `before_post`, `after_post`, `before_options`, `after_options`, `before_connect`, `after_connect`, etc.

### Plugin: Store

Save network traffic to a YAML file for later inspection.

```ruby
require 'evil-proxy'
require 'evil-proxy/store'

proxy = EvilProxy::HTTPProxyServer.new Port: 8080

proxy.store_filter do |req, res|
  # Optional: only store matching traffic.
  # Without a filter, all traffic is stored.
  res.unparsed_uri =~ /www.google.com/
end

trap "INT"  do proxy.shutdown end
trap "TERM" do proxy.shutdown end

proxy.start
# Traffic is saved to store.yml on shutdown.
```

### Plugin: Async

Start the proxy server asynchronously in a background thread. Useful for inspecting the store while the proxy is running.

```ruby
require 'evil-proxy'
require 'evil-proxy/async'
require 'evil-proxy/store'
require 'yaml'

proxy = EvilProxy::HTTPProxyServer.new Port: 8080
proxy.start

loop do
  puts proxy.store.to_yaml
  proxy.clean_store # if needed
  sleep 10
end
```

### Plugin: Selenium

Create a `Selenium::WebDriver::Proxy` instance for browser automation.

```ruby
require 'evil-proxy'
require 'evil-proxy/selenium'
require 'selenium/webdriver'

proxy = EvilProxy::HTTPProxyServer.new Port: 8080
proxy.start

driver = Selenium::WebDriver.for :chrome, proxy: proxy.selenium_proxy
```

## Development

After checking out the repo, run `bundle install` to install dependencies. Then run `bundle exec rspec` to execute the test suite.

## Contributing

1. Fork it (https://github.com/tnewaz84/evil-proxy/fork)
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Commit your changes (`git commit -am 'Add some feature'`)
4. Push to the branch (`git push origin my-new-feature`)
5. Create a new Pull Request

## License

This gem is available as open source under the terms of the [MIT License](LICENSE.txt).
