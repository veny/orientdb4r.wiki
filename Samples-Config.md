[[Home]]

## Logger
* by default to 'STDOUT' on level 'INFO'

```ruby
Orientdb4r.logger = Logger.new('/tmp/log.txt')
Orientdb4r.logger.level = Logger::DEBUG
```

## Connection Library
 * default: RestClient
```ruby
# Excon HTTP library with Keep-Alive connection
client = Orientdb4r.client :connection_library => :excon
```


## HTTP Proxy
```ruby
Orientdb4r.rest_proxy = 'http://proxy.example:8080'
# or
Orientdb4r.rest_proxy = ENV['http_proxy']
```