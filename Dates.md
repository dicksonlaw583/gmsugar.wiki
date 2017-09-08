## ```Date()```

Return the current date-time with current timezone settings.

### Example
```
now = Date();
```

## ```Date(timezone_code)```

Return the current date-time in the given timezone code (see: [Timezone abbreviations](https://en.wikipedia.org/wiki/List_of_time_zone_abbreviations)). Use ```""``` for your local timezone.

Note: If your local timezone's abbreviation is duplicated in the list above, please make sure that the line in this script corresponding to your locale is uncommented!

### Example
```
now_in_korea = Date("KST");
```

## ```Date(timezone_code, offset)```

Return the current date-time in the given timezone code (```""``` for the local timezone), plus an offset in hours.

### Example
```
now_in_utc_2 = Date("UTC", 2);
```

## ```Date(year, month, day)```

Return the date-time corresponding to midnight on the specified date.

### Example
```
unix_zero = Date(1970, 1, 1);
```

## ```Date(year, month, day, hour, minute, second)```

Return the date-time corresponding to the given date and time.

### Example
```
article_time = Date(2017, 9, 8, 1, 30, 25);
```