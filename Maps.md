## ```Map(...<key, value>...)```

Return a new map with the given set of key-value pairs.

Note: Nesting ```List()``` and ```Map()``` *will not* create a nesting link from the parent to the child. Use [[JSON]] constructors to build nested structures compatible with ```json_encode()``` and nested freeing.

### Example
```
scores = Map(
  "Alice", 583,
  "Bob", 907,
  "Caitlyn", 371,
  "David", 815,
  "Evelyn", 962,
  "Fred", 416
);
show_debug_message(scores[? "David"]); //815
```