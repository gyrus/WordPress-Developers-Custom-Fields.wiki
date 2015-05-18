I'm looking into abandoning development on this plugin, switching to [CMB2](https://github.com/WebDevStudios/CMB2), and contributing to that plugin.

Here's a list of things that I've grown used to in DCF, which seem to be missing in CMB2. For now I'll use CMB2's hooks, and later look into suggesting code for CMB2 itself. Below there's also a list of other notes on converting from DCF to CMB2.

## Wishlist

* **Restrict fields to users with particular capabilities.** For now, using [custom show_on filter](https://github.com/WebDevStudios/CMB2/wiki/Adding-your-own-show_on-filters).
* **Box description / intro**
* **Grouping by post_type etc. in select options** (see https://gist.github.com/jtsternberg/78a8eab48fb0ebae7515)
* **Config / restrictions for file uploads** (especially `file_restrict_to_type` as per [DCF](http://sltaylor.co.uk/wordpress/developers-custom-fields-docs/))

## Conversion notes

* The [`cmb2_show_on` filter](https://github.com/WebDevStudios/CMB2/wiki/Adding-your-own-show_on-filters) gets passed all metabox arguments. This means you can set up your own custom arguments for checking. I'm currently using a `show_on_multiple` to pass an array of arrays describing restriction conditions - it doesn't look like the normal `show_on` syntax is set up for that.