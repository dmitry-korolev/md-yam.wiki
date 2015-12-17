##### Avaiable fieldset types:

1. [Post metabox](#post-metabox-type--postmeta)
2. [User metabox](#usermeta-type--usermeta)
2. [Term metabox](#termmeta-type--termmeta)
3. [Dashboard widget](#dashboard-widget-type--dashboard)
4. [Admin menu page](#admin-menu-page-type--menu_page)
5. [Admin submenu page](#admin-submenu-page-type--submenu_page)

#### Common options
* **title** *(string, required)*. Title of the fieldset.
* **id** *(string, required)*. ID of the fieldset. Should be unique, and I'm not kidding.
* **group** *(string|bool, optional, default `false`)*. You can group fields by setting this option. This will make everything to be saved in one meta field (or site option) as an array. If `true`, will be equal to the `id`.
* **thin** *(bool, optional, default `'false`)*. If set to `true`, the fieldset will use thin styles (derived from core @media rules).
* **type** *(string, optional, default `'postmeta'`)*. Type of the fieldset.

#### Post metabox: 'type' => 'postmeta'
* **post_type** *(string, optional, default `null`)*. Post type slug. See the `$screen` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_meta_box#Parameters).
* **post_id** *(int|array, optional, default `false`)*. Post id. Single integer or an array of integers. The metabox would be shown only on the matched edit screens.
* **context** *(string, optional, default `'advanced'`)*. See the `$context` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_meta_box#Parameters).

#### Usermeta: 'type' => 'usermeta'
* **user_id** *(int|array, optional, default `false`)*. User id. Single integer or an array of integers. Fields would be shown only on the matched edit screens.

#### Termmeta: 'type' => 'termmeta'
* **taxonomy** *(int|array, optional, default `category`)*. Taxonomy slug.

#### Dashboard widget: 'type' => 'dashboard'
This type doesn't have any special options yet.

#### Admin menu page: 'type' => 'menu_page'
* **menu_title** *(string, optional, default `title`)*. The on-screen name text for the menu. See the `$menu_title` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_menu_page#Parameters).
* **capability** *(string, optional, default `'manage_options'`)*. The capability required for this menu to be displayed to the user. See the `$capability` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_menu_page#Parameters).
* **icon_url** *(string, optional, default `''`)*. The icon for this menu. See `$icon_url` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_menu_page#Parameters).
* **position** *(string, optional, default `NULL`)*. The position in the menu order this menu should appear. See the `$position` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_menu_page#Parameters).

#### Admin submenu page: 'type' => 'submenu_page'
* **parent_slug** *(string, optional, default `'options-general.php'`)*. The slug name for the parent menu. See the `$parent_slug` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_submenu_page#Parameters).
* **menu_title** *(string, optional, default `title`)*. The on-screen name text for the menu. See the `$menu_title` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_submenu_page#Parameters).
* **capability** *(string, optional, default `'manage_options'`)*. The capability required for this menu to be displayed to the user. See the `$capability` parameter on the [Codex](https://codex.wordpress.org/Function_Reference/add_submenu_page#Parameters).