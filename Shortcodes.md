## [slt-cf-gmap]

This shortcode, when used in a post's content, will display the map (if available) for that post. You can use the following optional attributes:

* **name** (string) (default: value set for the first map field) - The name of the map field to use. By default, the first map field set for the post will be used.
* **width** (integer) (default: value set the the map field) - Width in pixels.
* **height** (integer) (default: value set the the map field) - Height in pixels.

The map container generated will have the ID `{$name}_map_container`.