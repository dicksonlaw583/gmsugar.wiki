## ```Array2(height, width, ...)```

Return a new 2D array, with the provided content added in row-major order. This is the usual use case.

### Example

```
stats = Array2(3, 5
  "Alice", "Anderson", 52, 77, 92,
  "Bob", "Brown", 92, 55, 49,
  "Caitlyn", "Cortland", 65, 81, 56
);
show_debug_message(stats[0, 1]); //"Anderson"
```

## ```Lattice(width, height, ...)```

Return a new 2D array, with the provided content added in column-major order. This is better for visual representations.

### Example

```
minefield = Lattice(8, 8,
  0, 0, 0, 0, 0, 0, 0, 0,
  0, 1, 0, 0, 0, 0, 1, 0,
  0, 0, 0, 0, 0, 0, 0, 0,
  0, 0, 1, 0, 1, 1, 0, 0,
  0, 0, 0, 0, 0, 0, 0, 0,
  0, 0, 0, 0, 0, 0, 0, 1,
  0, 0, 0, 0, 0, 1, 0, 0,
  1, 0, 0, 0, 0, 0, 0, 0
);
show_debug_message(minefield[2, 3]); //1
```

## ```lattice_width(lattice)```

Return the "width" of a 2D array declared in column-major order with ```Lattice()``` above.

### Example:
```
minimap = Lattice(2, 3,
  0, 0,
  0, 1,
  0, 0
);
show_debug_message(lattice_width(minimap)); //2
```

## ```lattice_height(lattice)```

Return the "height" of a 2D array declared in column-major order with ```Lattice()``` above.

### Example:
```
minimap = Lattice(2, 3,
  0, 0,
  0, 1,
  0, 0
);
show_debug_message(lattice_height(minimap)); //3
```