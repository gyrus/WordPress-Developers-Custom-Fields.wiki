## Registering boxes and fields

`<?php slt_cf_register_box( $box ); ?>`

`$box` is an array of values defining the box:

* **type** ( string | array ) ( post | user | attachment ) (required) - The type of box, i.e. which type of object its fields are applied to. You can pass multiple values in an array.
* **id** (string) (required) - A unique ID for the box.
* **title** (string) (required) - A title for the box.
* **description** (string) (optional) - A description for the box.
* **context** (string) ( normal | advanced | side | above-content ) (optional) (default: 'advanced') - The context for boxes on post edit screens, i.e. where on the edit screen it appears. A special value, `above-content`, will place the box using the `normal` setting in the `add_meta_box` function, but then use jQuery to place it above the content editor.
* **priority** (string) ( low | default | high ) (optional) (default: 'default') - On post edit screens, this governs how high up within the box's context it will appear.
* **fields** (array) (required) - The field definitions for this box.

The fields array should contain an array for each field, defining the following values:

* **name** (string) (required) - A unique name for the field.
* **label** (string) (required) - A label for the field. For multiple checkboxes and radio buttons, this label is actually for the legend element; each input's label is created from the specified options.
* **type** (string) ( text | textarea | textile | wysiwyg | select | file | radio | checkbox | checkboxes | date | gmap | notice ) (optional) (default: 'text' ) - The type of input for the field. Note: file uploads are currently not allowed for user profiles; attachments can currently only accept text and select types. The `notice` field type isn't an actual form field; just use the `description` parameter to output a notice to the user.
* **scope** (array) (required) - For fields in post meta boxes, the scope defines which post type(s) the field should apply to. To apply to posts (of any type) assigned to terms in a taxonomy, pass the taxonomy name as the key, with an array of term names as the value, e.g. `array( 'category' => array( 'A Category' ) )`. Likewise, to apply to pages associated with particular templates, use `array( 'template' => array( 'page_template.php' ) )`. For fields in user profiles, the scope defines which user role(s) the field should apply to. For fields for attachments, the scope can define the MIME types the field should apply to; pass an empty array to apply to all attachments. To apply to particular posts, users or attachments by ID, use something like `array( 'posts' => array( 49, 66 ) )`. To exclude particular posts or attachments, add `'except_posts' => array( 67, 42 )` to the array. There's also an `except_users` option to exclude particular users.
* **label_layout** (string) ( block | inline ) (optional) (default: 'block') - How to position the label in relation to the input. 'block' puts the label on its own line above the input. For text, file uploads and selects, 'inline' will put the input on the same line as the label. Textarea and WYSIWYG fields always have 'block' labels; single checkboxes always have 'inline' labels.
* **hide_label** (boolean) (optional) (default: false) - Whether to hide the label. Use with care!
* **file_button_label** (string) (optional) (default: 'Select file') - A label for the button in when field type is `file`.
* **file_removeable** (boolean) (optional) (default: true) - For `file` fields, this signals whether to include a checkbox to remove the file from the field.
* **input_prefix** (string) (optional) - A prefix to place before the input. Only applicable to text and single-choice select fields.
* **input_suffix** (string) (optional) - A suffix to place after the input. Only applicable to text and single-choice select fields.
* **description** (string) (optional) - A description for the field.
* **default** (mixed) (optional) - Default value(s) for the field. For multiple select inputs and checkboxes, this should be an array of values. For `gmap` fields, it should also be an array, with the following keys: `centre_latlng`, `zoom`, `marker_latlng`.
* **multiple** (boolean) (optional) (default: false) - For select inputs, whether the select should allow multiple values.
* **options_type** (string) ( static | posts | users | terms ) (optional) (default: 'static') - For multiple select inputs and checkboxes, what type of options are being supplied. 'static' means you need to supply the options; 'posts' means the input will be populated with the results of a `get_posts` query; 'users' means the input will be populated with users; 'terms' means the input will be populated with taxonomy terms.
* **options** (array) (optional) - For 'static' options type fields (see above), an array of option values. The format should be: `array( 'Field label 1' => 'Field value 1', 'Field label 2' => 'Field value 2' )`. Option groups for select inputs are supported; include entries in the array like this: `array( 'Option group label' => '[optgroup]' )`.
* **options_query** (array) (optional) (default for posts: `array( 'posts_per_page' => -1 )`; default for users: `array()`) - For 'posts' option type fields, this value is passed to `get_posts` to populate the options. For 'users' option type fields, this should be an array of roles from which users are selected; an empty value means all users. For 'terms' option type field, this should be the name of a taxonomy. Dynamic placeholders can also be used: see [Option query placeholders][Option-query-placeholders].
* **no_options** (string) (optional) (default: 'No options to choose from.' ) - Text to display if there's no options returned for populating the field.
* **exclude_current** (boolean) (optional) (default: true) - For posts and users options queries, whether to exclude the object being edited from the options.
* **single** (boolean) (optional) (default: true) - For fields that have multiple values (e.g. multiple checkboxes and selects), setting this to `false` will create multiple fields in the `postmeta` table, instead of storing a serialized array of values in one field. This allows for more flexible use of the `meta_query` parameter for queries. When you grab this kind of field with all other fields using `slt_cf_all_field_values`, remember to pass this field's key in the `$multiple_fields` array.
* **required** (boolean) (optional) (default: false) - Currently only relevant for non-static options type fields. By default, an empty option will be included to allow no option to be selected. The empty option will use the `empty_option_text` value.
* **empty_option_text** (string) (optional) (default: '[None]') - If `required` is false, this is the text used for the empty option.
* **group_options** (boolean) (default: false ) - For non-static option types, setting this to true means the items will be grouped, e.g. for users, by role; for posts, by category.
* **width** (integer) (optional) - A width in em units for the input. For the `gmap` field type, the unit is pixels.
* **height** (integer) (optional) - A height in em units for the input. For the `gmap` field type, the unit is pixels.
* **capabilities** (array) (optional) (default for posts: `array( 'edit_posts' )`; default for users: `array( 'edit_users' )`) - The capabilities define which capabilities allow a user to manage this field. The field will appear for a user who has *any* of the capabilities given.
* **charcounter** (boolean) (optional) (default: false) - For textarea and textile fields, whether a JavaScript character counter should appear.
* **allowtags** (array) (optional) - For text and textarea field types, this array can specify HTML tags to be allowed, e.g. `array( 'a', 'em', 'strong' )`. By default, all tags are stripped.
* **autop** (boolean) (optional) (default: false) - For textarea and textile fields, whether to automatically add paragraph and line break tags.
* **preview_size** (string) ( thumbnail | medium | large | full ) (optional) (default: 'medium') - For file uploads, this specifies the size of image that should be shown when an image has been uploaded.
* **datepicker_format** (string) (optional) (default: `datepicker_default_format`) - The format for the jQuery datapicker. For available formats, see <http://docs.jquery.com/UI/Datepicker/formatDate>. Note that if you're going to order queries by this field, you'll need to format accordingly, e.g. "yy/mm/dd".
* **location_marker** (boolean) (optional) (default: true) - For `gmap` fields, this flag signals whether or not a marker can be placed to pinpoint a location.
* **gmap_type** (string) (optional) ( 'hybrid' | 'roadmap' | 'satellite' | 'terrain' ) (default: 'roadmap') - For `gmap` fields, sets the initial map view type.

## Settings

`<?php slt_cf_setting( $key, $value ); ?>`

* **$key** (string) (required) - The key of the setting you want to update
* **$value** (mixed) (required) - The value you want to set the setting to

See [[Configuration]] for the various settings.
