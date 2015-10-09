This field types use default wordpress media upload feature. The main difference between this two types is the special thumbnail container in the image template.
##### Defaults
```
'type' => 'wp-file', // or 'wp-image',
'class' => 'regular-text',
'options' => [
    'value_type' => 'url' // 'id' for 'wp-image'
```

##### Optional
* **value_type** *(string, optional, default `id` for `'wp-image'` and `url` for `'wp-file'`)*. Type of attachment metadata you want to see as a value of an input. Many options are available, but I can't see why you'd want to use something different from `id` or `url`. Seriously, why would you?