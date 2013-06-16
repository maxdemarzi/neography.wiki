Create schema indexes:
```ruby
@neo.create_schema_index(label, string_array)              # Create an index on the property of label
@neo.create_schema_index("person", ["name"])               # Create an index on the name property of person
@neo.create_schema_index("person", ["name", "ssn"])        # Create an index on multiple properties
```

Get schema indexes:
```ruby
@neo.get_schema_index(label)                               # Get the indexes of a label
@neo.get_schema_index("person")                            # Get the indexes of the person label
```

Delete schema indexes:
```ruby
@neo.delete_schema_index(label, property)                  # Delete an index from a label
@neo.delete_schema_index("person", "ssn")                  # Delete the ssn index from the person label
```