Very basic implementation of ACE editor. To add new themes or languages you have to manually upload them to `assets/js/ace/` folder. I didn't add many of them, 'cause I didn't need to. Sorry. See [full list](https://github.com/ajaxorg/ace-builds/tree/master/src-min-noconflict) of themes and supported languages.
##### Defaults
```
'type' => 'code-editor',
'class' => 'md-codeeditor-container',
'attributes' => [
    'height' => '100px',
    'width' => '100%',
    'max-width' => '800px'
],
'options' => [
    'language' => 'text',
    'theme' => 'chrome'
]
```

##### Optional
* **language** *(string, optional)*. Programming language mode. Available by default: `text`, `css`, `html`, `javascript` and `php`.
* **theme** *(string, optional)*. Theme of the editor. Available by default: `chrome` (light theme) and `monokai` (dark theme).