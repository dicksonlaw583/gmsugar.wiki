## ```Clickable(x, y, sprite, url_or_callback, [...<param_name, param_value>...])```

Return the ID of a new HTML5 clickable. Parameters can optionally be added in pairs. Available parameters are:

- ```frame```: The subimage number of the sprite to use for this clickable. Default: 0
- ```target```: The link target of the clickable. Default: ```_self```
- ```css-*```: Sets the CSS property where the ```*``` is. For example, ```css-opacity``` controls the transparency.
- Additional parameters specified on the Manual entry for ```clickable_add()``` can also be used (e.g. ```height```, ```width```, etc.)

### Example
```
my_website_link = Clickable(room_width-sprite_width-16, room_height-sprite_height-16, sprite_index, "https://www.myhome.net",
  "target", "_blank",
  "css-opacity", 0.8
);
```