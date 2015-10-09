Basic code looks like that:

```php
    function my_metabox() {
        
        $options = [
            'title' => 'Test metabox',
            'id' => 'unique_id'
        ];
        
        $fields = [
            [
                'title' => 'Textield',
                'type' => 'text',
                'id' => 'unique_meta_id',
            ]
        ];
        
        md_yam_mf( $options, $fields );

    }
    add_action('md_yam_init', 'my_metabox');
```
This code will create a basic metabox with one text field. It will be added to all post types. Note that the variable `$fields` is an array of arrays. `'md_yam_mf'` should be placed in a function, hooked to `'md_yam_init'`.

#### Common options
* **title** *(string, required)*. Title of the fieldset.
* **id** *(string, required)*. ID of the fieldset. Should be unique, and I'm not kidding.
* **group** *(string|bool, optional, default `false`)*. You can group fields by setting this option. This will make everything to be saved in one postmeta (or site option) as an array. If `true`, will be equal to the `id`.
* **thin** *(bool, optional, default `'false`)*. If set to `true`, the fieldset will use thin styles (derived from core @media rules).
* **type** *(string, optional, default `'postmeta'`)*. Type of the fieldset.

Avaiable fieldset types:

1. Post metabox
2. User metabox
3. Dashboard widget
4. Admin menu page
5. Admin submenu page