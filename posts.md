You can pass a prearranged array of post objects in `'values'` field OR use the `'post_type'` special property.

##### Defaults
```
'type' => 'posts',
'options' => [
    'posts_per_page' => -1,
    'post_type' => 'page',
    'post_status' => 'any'
]
```

##### Optional
* **values** *(array, optional, default null)*. An array of WP_Posts objects.
Also see https://codex.wordpress.org/Template_Tags/get_posts. 

Example:
```
'values' => $posts_array // Array of WP_Post objects
```
