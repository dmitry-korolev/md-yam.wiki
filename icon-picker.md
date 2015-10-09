You can pass a prearranged array of icons names in `'values'` field. Don't forget to enqueue appropriate styles for the admin area. If nothing is provided, MD YAM will use default Wordpress Dashicons. Examples will be added soon.
##### Defaults
```
'type' => 'icon-picker'
```

##### Optional
* **values** *(array, optional, default null)*. An array of icon classes.
* **prefix** *(string, optional, default `dashicons dashicons-`)*. Prefix to be used with each icon name.

Example:
```
'values' => $icons, // An array of icon classes.
'options' => [
    'prefix' => 'my-icon-set-'
]
```