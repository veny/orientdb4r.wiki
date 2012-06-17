[[Home]]

* see [[Samples Class]] (Create Class) for definition of the class used here

## Create

```ruby
rid = client.create_document({ '@class' => CLASS, 'prop1' => 1, 'prop2' => 'text' })
  => "#6:0"
# or error if no mandatory property presented
client.create_document({ '@class' => 'MyClass', 'prop1' => 1 })
 => Orientdb4r::DataError: 500 Internal Server Error
	from /home/veny/projects/orientdb4r/lib/orientdb4r/rest/client.rb:155:in `rescue in create_document'
	from ...
```

## Read

```ruby
client.get_document rid
 => {"@type"=>"d", "@rid"=>"#6:0", "@version"=>0, "@class"=>"MyClass", "prop1"=>1, "prop2"=>"text"}
# or bad RID
client.get_document '#6:1'
 => Orientdb4r::NotFoundError: 500 Internal Server Error
	from /home/veny/projects/orientdb4r/lib/orientdb4r/rest/client.rb:171:in `rescue in get_document'
	from ...
```

## Update

```ruby

```

## Delete

```ruby
```