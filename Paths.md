## ```Path(...)```

Return a new straight path with the given settings-value and x-y point pairings.

Available settings:
- ```"closed"```: Whether the path is closed. (default: false)
- ```"speed"```: The speed to use for subsequent points. (default: 100)
- ```"speed_point"```: The speed to use for the next point only, then revert to the default.

### Example
```
house_path = Path(
  "closed", true,
  "speed", 80,
  100, 0,
  0, 50,
  "speed_point", 60,
  0, 100,
  200, 100,
  200, 50
);
```

### ```CurvePath(...)```

Return a new curved path with the given settings-value and x-y point pairings.

Available options:
- ```"absolute_point"```: Force the path to pass through the next point. You can use this to create cusp points like the valley in a heart shape, or a series of them to create a polygonal section.
- ```"closed"```: Whether the path is closed. (default: false)
- ```"precision"```: Set the precision of the path, from 1-8. (default: 4)
- ```"speed"```: The speed to use for subsequent points. (default: 100)
- ```"speed_point"```: The speed to use for the next point only, then revert to the default.

### Example
```
blob_path = CurvePath(
  0, 200,
  "speed_point", 50,
    50, 100,
  "absolute_point", true,
    100, 200,
  "speed", 50,
    150, 100,
    200, 0,
    "speed_point", 25,
      175, 400,
    100, 400,
  "speed", 100,
  25, 400
);
```