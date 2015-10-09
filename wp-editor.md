Uses default wordpress visual editor. This field type doesn't accept any attributes.
##### Defaults
```
'type' => 'wp-editor'
```

##### Optional
* **tinymce** *(array, optional, default `array()`)*. An array of tinymce options. Will be passed directly to the `wp_editor`. See the [Codex](https://codex.wordpress.org/Function_Reference/wp_editor).

Example:
```
'options' => [
    'tinymce' => $tinymce // An array of tinymce options.
]
```