The plugin provides various hooks to let developers extend its functionality without hacking the plugin code.

**slt_cf_init** (action) - A generic hook, mostly for dependent plugins to hook to - see: http://core.trac.wordpress.org/ticket/11308#comment:7

**slt_cf_init_boxes** (filter) - This is applied to the registered boxes array after it's been initialized. Should return the possibly modified boxes array.

**slt_cf_check_scope** (filter) - Run when none of the built-in scope checks matches. Should return a boolean value which determines whether the scope check has passed or not. Seven arguments are passed to help decide on the scope check outcome:

* `$scope_match` (boolean) - the current value of the scope match test (usually false)
* `$request_type` (string) - the type of the current admin request, e.g. 'post' for any type of post editing or 'user' for editing a user profile
* `$scope` (string) - the scope of the current request, e.g. the post type or user's role
* `$object_id` (integer) - the ID of the post or user being edited
* `$scope_key` (mixed) - the key of the scope being checked
* `$scope_value` (mixed) - the value of the scope being checked
* `$field` (array) - the settings for the field being checked

Example:

	add_action( 'slt_cf_check_scope', 'my_scope_check', 10, 7 );
	function my_scope_check( $scope_match, $request_type, $scope, $object_id, $scope_key, $scope_value, $field ) {
		// This example will make sure fields with a 'global' scope apply everywhere the containing box appears
		if ( $scope_key == 'global' )
			$scope_match = true;
		return $scope_match;
	}

**slt_cf_populate_options** (filter) - Run when none of the built-in option types match. Should return an array of options for select, checkboxes, radios, etc., in the same format as described for the `options` passed when `options_type` is 'static'.  Five arguments are passed to help decide on how to populate the options:

* `$options` (array) - the current array of options (usually empty)
* `$request_type` (string) - the type of the current admin request, e.g. 'post' for any type of post editing or 'user' for editing a user profile
* `$scope` (string) - the scope of the current request, e.g. the post type or user's role
* `$object_id` (integer) - the ID of the post or user being edited
* `$field` (array) - the array of settings for the field being checked

**slt_cf_pre_save_value** (filter) - Run just before the custom field value is saved. Should return the possibly modified value. Five arguments are passed:

* `$value` (mixed) - the field value
* `$request_type` (string) - the type of the current admin request, e.g. 'post' for any type of post editing or 'user' for editing a user profile;
* `$object_id` (integer) - the ID of the post or user being edited
* `$object` (object) - the entire object being edited
* `$field` (array) - the array of settings for the field being saved.

Example:

	add_action( 'slt_cf_pre_save_value', 'my_value_filter', 10, 5 );
	function my_value_filter( $value, $request_type, $object_id, $object, $field ) {
		// This example will make sure the 'important-notice' field has 'IMPORTANT!' prepended
		if ( $field['name'] == 'important-notice' && ! empty( $value ) && substr( $value, 0, 10 ) != 'IMPORTANT!' )
			$value = 'IMPORTANT! ' . $value;
		return $value;
	}

**slt_cf_pre_save** (action) - Run just before the custom field is saved.