## List(...)

Return a new list with the given content in order.

Note: Nesting ```List()``` and ```Map()``` *will not* create a nesting link from the parent to the child. Use [[JSON]] constructors to build nested structures compatible with ```json_encode()``` and nested freeing.

### Example
```
names = List("Alice", "Bob", "Caitlyn", "David", "Evelyn", "Fred");
```