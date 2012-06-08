[[Home]]

## Create Database

```ruby
client = Orientdb4r.client
client.connect :database => 'temp', :user => 'admin', :password => 'admin'

# use the same user as for 'connect'
client.create_database :database => 'NewDB'
# or define a specific one
client.create_database :database => 'NewDB', :user => 'root', :password => 'root'
```

### Drop Database

* there is no way how to drop database right now because I don't know such method on REST API