## ```Buffer(...<key, value>...)```

Return a new grow buffer with the given type-value pairings inserted into it in order.

### Example
```
message_to_client = Buffer(
  buffer_u8, 1,
  buffer_string, name,
  buffer_f32, x,
  buffer_f32, y
);
```

## ```Buffer(filename, [length, [offset]])```

Return a new grow buffer with bytes read from the given file. You can optionally specify the number of bytes to read (default: the size of the file) and the offset to read from (default: 0).

### Example
```
data = Buffer(working_directory + "data.bin");
```

## ```FastBuffer(...)```

Return a new fast buffer with the given bytes in order. Bytes can be given as reals (as-is), single-character strings (interpreted with ```ord()```) or undefined (interpreted as 0).

### Example
```
fast_buffer = FastBuffer($EF, $BB, $BF, "w", "a", "a", "h", "o", "o", undefined);
```

## ```FastBuffer(filename, [length, [offset]])```

Return a new fast buffer with bytes read from the given file. You can optionally specify the number of bytes to read (default: the size of the file) and the offset to read from (default: 0).

### Example
```
noise_data = FastBuffer(working_directory + "noise.bin");
```

## ```FixedBuffer(...)```

Return a new fixed buffer with the given bytes in order. Bytes can be given as reals (as-is), single-character strings (interpreted with ```ord()```) or undefined (interpreted as 0).

### Example
```
fixed_buffer = FixedBuffer("h", "e", "l", "l", "o", 0);
```

## ```FixedBuffer(filename, [length, [offset]])```

Return a new fixed buffer with bytes read from the given file. You can optionally specify the number of bytes to read (default: the size of the file) and the offset to read from (default: 0).

### Example
```
map_data = FixedBuffer(working_directory + "map.bin");
```

## ```WrapBuffer(...)```

Return a new wrap buffer with the given bytes in order. Bytes can be given as reals (as-is), single-character strings (interpreted with ```ord()```) or undefined (interpreted as 0).

### Example
```
wrap_buffer = WrapBuffer(0, 2, 4, 6, 8, 10);
```

## ```WrapBuffer(filename, [length, [offset]])```

Return a new wrap buffer with bytes read from the given file. You can optionally specify the number of bytes to read (default: the size of the file) and the offset to read from (default: 0).

### Example
```
loop_data = FixedBuffer(working_directory + "loop.bin");
```
