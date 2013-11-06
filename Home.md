## To do / Ideas

<ul>
<li>Use <code>user_can_richedit</code> for outputting WYSIWYG fields? Fallback to textarea?</li>
<li>Post formats for field <code>scope</code></li>
<li>More targetted script / CSS inclusion</li>
<li>Proper errors for missing 'type' parameter for boxes</li>
<li>A <code>reciprocal</code> flag for fields. That is, if a field on post edit screens allows the selection of users, and the <code>reciprocal</code> flag is set, user profiles would automatically allow selection of the posts they're attached to.</li>
<li>Add support for multiple values for the same field (underway but stalled - called 'cloning')</li>
<li>Extend use of <code>required</code> field setting to enforce validation of field entries</li>
<li>The capabilities system could be improved. Currently, if a field applies to a post type and a user role, you have to supply capabilities to edit that post type and to edit users for the capabilities check; if the user has either, they'll be able to use that field. Should capabilities be more closely related to corresponding items in the scope array?</li>
<li>Add more hooks?</li>
<li>File uploads for user profiles - how to 'attach' media library items to users?</li>
<li>Add validation mechanisms</li>
<li><code>slt_cf_field_value</code> to handle echoing non-string values?</li>
<li>Add the ability to apply taxonomies to uploaded files (e.g. categories to PDF uploads).</li>
</ul>
