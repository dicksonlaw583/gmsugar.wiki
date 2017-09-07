## ```Grid(width, height, ...)```

Return a new grid with the specified content in column-major order (i.e. x-y coordinates).

### Example:
```
grid = Grid(3, 4,
  "Alice", 6, 5,
  "Bob", 3, 7,
  "Caitlyn", 1, 4,
  "David", 8, 2
);
show_debug_message(grid[# 2, 3]); //2
```