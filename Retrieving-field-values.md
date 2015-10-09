You can retrieve all field values in a standart way of course - with the help of standart Wordpress functions.
But MD YAM provides another method, which (sometimes) can be more handy. 
Here it is:
```php
md_get_field( string $fieldset_id, string $field_name [, int $object_id = null] )
```
Obviously, you can't use this function to get fields, which are not registered via MD YAM. So what's the point, you may ask. What are the benefits? I'll tell ya. First, you don't have to worry about grouped values. Second, you don't have to worry about defaults. Yep, just setup a fieldset, provide defaults, and that's all.
Here is a little example:

```php
    function my_metabox() {

        $options = [
            'title' => 'Test metabox',
            'id' => 'unique_id',
            'type' => 'dashboard',
            'group' => true
        ];

        $fields = [
            [
                'title' => 'Textield',
                'type' => 'text',
                'id' => 'unique_meta_id',
                'default' => 'I am the default value!'
            ]
        ];

        md_yam_mf( $options, $fields );

    }
    add_action('md_yam_init', 'my_metabox');
```
Compare:
```php
// Version 1
$myoption = get_option('unique_id');
if ( $value ) { // You have to check if option exists.
    $value = $value['unique_meta_id'];
}
if ( !$value ) { // You have to check if particular field exists.
    $value = 'I am the default value!'; // You have to provide default value. Again!
}
echo $value; // 'I am the default value!'

// Version 2
echo md_get_field( 'unique_id', 'unique_meta_id' ); // 'I am the default value!'
```
Isn't it nice?