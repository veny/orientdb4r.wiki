[[Home]]

## Connect

```ruby
client = Orientdb4r.client 
# or
client = Orientdb4r.client :host => 'any.host.com', :port => 2480, :ssl => false

client.connect :database => 'temp', :user => 'admin', :password => 'admin'
```

## Disconnect

```ruby
client.disconnect
```