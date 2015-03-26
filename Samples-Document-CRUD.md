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
doc = client.get_document rid
doc['prop1'] = 2
doc['prop2'] = 'new text'
client.update_document doc
 => "Record #6:0 updated successfully."
# or bad version number
doc['@version'] = 20
client.update_document doc
 => Orientdb4r::DataError: 409 Conflict
	from /home/veny/projects/orientdb4r/lib/orientdb4r/rest/client.rb:190:in `rescue in update_document'
	from ...
```

## Delete

```ruby
client.delete_document rid
# and again -> document already does not exist 
client.delete_document rid
 => Orientdb4r::DataError: 404 Resource Not Found: com.orientechnologies.orient.core.exception.ORecordNotFoundException: The record with id #6:0 was not found
	from /home/veny/projects/orientdb4r/lib/orientdb4r/rest/client.rb:205:in `rescue in delete_document'
	from ...
```

## Batch

```ruby
client.batch({:transaction => true, :operations => [
    {:type => :c, :record => {'@class' => 'MyClass', :prop2 => 'foo'}},
    {:type => :d, :record => {'@rid' => '#12:13'}}
]})
 => {"result"=>[]}
```
