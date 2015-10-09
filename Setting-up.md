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
