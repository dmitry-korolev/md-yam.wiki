Each field definition comprises two parts. First part consists of [common options](#common-properties) and second part consists of special options. Special options vary due to field type and should be stored in an `'options'` key of a field array.

#### Common properties
* **title** *(string, required)*. Field title.
* **name** *(string, required)*. Field name.
* **type** *(string, required)*. Field type. See available field types below.
* **descripion** *(string, optional, default `null`)*. Description for the field.
* **default** *(any, optional, default `null`)*. Default value for the field.
* **class** *(string, optional, default varies)*. You can use this option to set special class to the input. Note, this will replace default class.
* **attributes** *(array, optional, default `null`)*. You can pass any attributes to the field as a key-value array. E.g. `'placeholder' => 'My placeholder'` will transform into `placeholder="My placeholder"`
* **options** *(array, optional, default varies)*. Use this to store special options.

#### Available field types.
* Basic inputs:
  * [text](text)
  * [textarea](textarea)
  * [checkbox](checkbox)
  * [radio](radio)
  * [select](select)
  * HTML5 inputs. Almost any input which uses `<input type="%type%">` syntax. Mechanism is simple: MD YAM searches for a %field-type%.php file, and if it's not found, uses text input template.
* Special inputs:
  * [wp-color](wp-color) - [wpColorPicker](https://make.wordpress.org/core/2012/11/30/new-color-picker-in-wp-3-5/).
  * [wp-editor](wp-editor) - [wp_editor](https://codex.wordpress.org/Function_Reference/wp_editor).
  * [posts](posts) - posts dropdown.
  * [icon-picker](icon-picker)
  * [wp-image, wp-file](wp-file) - [WP media uploader](https://codex.wordpress.org/Javascript_Reference/wp.media).
  * [code-editor](code-editor) - [ACE Editor](http://ace.c9.io/).