## ```PriorityQueue(...<value, priority>...)```

Return a new priority queue containing the given value-priority pairs.

### Example
```
tasks = PriorityQueue(
  "File taxes", 6,
  "Feed cat", 4,
  "Reply to client", 5,
  "Play Backgammon", 2
);
show_debug_message(ds_priority_find_max(tasks)); //"File taxes"
```