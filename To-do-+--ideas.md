* Ability to turn major components, e.g. GMaps, on / off
* More targetted script / CSS inclusion
* GMap output for users? Default object ID for users is current user - doesn't work for user profile front-end output
* Proper errors for missing 'type' parameter for boxes
* A `reciprocal` flag for fields. That is, if a field on post edit screens allows the selection of users, and the `reciprocal` flag is set, user profiles would automatically allow selection of the posts they're attached to.
* Add support for multiple values for the same field (underway - called 'cloning')
* Extend use of `required` field setting to enforce validation of field entries
* The capabilities system could be improved. Currently, if a field applies to a post type and a user role, you have to supply capabilities to edit that post type and to edit users for the capabilities check; if the user has either, they'll be able to use that field. Should capabilities be more closely related to corresponding items in the scope array?
* Add more hooks?
* More control over TinyMCE, removing irrelevant buttons, etc.
* File uploads for user profiles - how to 'attach' media library items to users?
* Add validation mechanisms
* `slt_cf_field_value` to handle echoing non-string values?