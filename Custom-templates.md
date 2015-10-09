You can override old and/or create new templates easily. Of course, you can just edit template files in /templates/ folder, but this can cause some problems with updating your MD YAM installation. Prefered way of working with custom templates is described below.

1. Copy entire `/templates/` folder to your theme root. If you use child theme -- to the child theme root.
2. Rename that folder to `'md-yam'`.
3. Type templates: `%THEME-ROOT%/md-yam/types/%FIELDSET-TYPE%.php`.
4. Field templates: `%THEME-ROOT%/md-yam/fields/%FIELD-TYPE%.php`.
5. Other templates (tabs, blocks, headings): `%THEME-ROOT%/md-yam/helpers/%TEMPLATE%.php`.