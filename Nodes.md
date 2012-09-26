## Create nodes

Create nodes in Neo4j as follows:

```ruby
@neo.create_node                                           # Create an empty node
@neo.create_node("age" => 31, "name" => "Max")             # Create a node with some properties
@neo.create_unique_node(index_name, key, unique_value,     # Create a unique node
                        {"age" => 31, "name" => "Max"})    # this needs an existing index
```

## Get nodes

```ruby
@neo.get_root                                              # Get the root node
@neo.get_node(node2)                                       # Get a node and its properties
```

## Delete nodes

```ruby
@neo.delete_node(node2)                                    # Delete an unrelated node
@neo.delete_node!(node2)                                   # Delete a node and all its relationships
```
