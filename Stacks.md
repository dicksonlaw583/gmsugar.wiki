## ```Stack(...)```

Return a stack with content added last to first in order. The first item to be popped is the first argument, if given. This order allows you to visually build the stack with the entry to pop on top.

### Example
```
deck = Stack(
  "Card 1",
  "Card 2",
  "Card 3"
);
show_debug_message(ds_stack_top(deck)); //"Card 1"
```