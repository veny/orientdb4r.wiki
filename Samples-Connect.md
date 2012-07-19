[[Home]]

## Connect

```ruby
# create client for http://localhost:2480 by default
client = Orientdb4r.client 
# or
client = Orientdb4r.client :host => 'any.host.com', :port => 2480, :ssl => false

client.connect :database => 'temp', :user => 'admin', :password => 'admin'
```

## Disconnect

```ruby
client.disconnect
```


## Server Info

```ruby
# additional authentication to the server with a user that has rights to 'server.info' resource
client.server :user => 'root', :password => 'root'
 => {"connections"=>[{"connectionId"=>"9", "remoteAddress"=>"/127.0.0.1:49546", "db"=>"-", "user"=>"-", ...
```