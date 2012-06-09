[[Home]]

## Create Class

```ruby
client = Orientdb4r.client
client.connect :database => 'temp', :user => 'admin', :password => 'admin'


```

## Get Class

```ruby
client.get_class 'OUser'
 => {"name"=>"OUser", "superClass"=>"", "alias"=>nil, "clusters"=>[4], "defaultCluster"=>4, "records"=>3, "properties"=>[{"name"=>"roles", "linkedClass"=>"ORole", "type"=>"LINKSET", "mandatory"=>false, "notNull"=>false, "min"=>nil, "max"=>nil}, {"name"=>"name", "type"=>"STRING", "mandatory"=>true, "notNull"=>true, "min"=>nil, "max"=>nil}, {"name"=>"password", "type"=>"STRING", "mandatory"=>true, "notNull"=>true, "min"=>nil, "max"=>nil}]}
```

## Drop Class

```ruby
client.drop_class 'MyClass'
```