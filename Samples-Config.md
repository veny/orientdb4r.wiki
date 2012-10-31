[[Home]]

## Logger
* by default to 'STDOUT' on level 'INFO'

```ruby
Orientdb4r.logger = Logger.new('/tmp/log.txt')
Orientdb4r.logger.level = Logger::DEBUG
```

## Connection Library
 * default: [RestClient](http://rubygems.org/gems/rest-client)
```ruby
# Excon HTTP library with Keep-Alive connection
client = Orientdb4r.client :connection_library => :excon
```

## HTTP Proxy
```ruby
client = Orientdb4r.client :proxy => 'http://proxy.example:8080'
# or
client = Orientdb4r.client :proxy => ENV['http_proxy']
```

## User-Agent
```ruby
client = Orientdb4r.client :user_agent => 'Mozilla/5.0'
```
