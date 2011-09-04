## Constants

Some defaults will be overridden if the relevant constant is defined in `wp-config.php`.

* **SLT_CF_USE_GMAPS** (boolean) (default: true) - If set to `false`, disables all Google Maps functionality.

## Settings

By design, this plugin has no settings page. To change any of the default settings, use `slt_cf_setting` to set the following keys to the required values. (See [[Functions]] for syntax.)

* **prefix** (string) (default: '\_slt\_') - To avoid clashes with other plugins, all custom fields are stored in the database with a prefix on the key name. An underscore at the start means these values won't show up in the default WordPress custom fields meta box. If you want to use a different prefix, set it at the start of your theme's `functions.php` before you start using any custom fields, and never change it!
* **hide_default_custom_meta_box** (boolean) (default: true) - Whether or not to hide the default custom fields meta box on post edit screens.
* **css_url** (string) - The URL of a stylesheet file to override the built-in `slt-cf-admin.css` stylesheet.
* **datepicker_css_url** (string) - The URL of a stylesheet file to override the built-in theme for the jQuery datepicker (Smoothness).
* **datepicker_default_format** (string) (default: 'dd/mm/yy') - The default format for the jQuery datapicker. For available formats, see http://docs.jquery.com/UI/Datepicker/formatDate. This can be overridden for particular fields. NOTE: Change this to 'yy/mm/dd' if you want to be able to easily sort by date fields!
