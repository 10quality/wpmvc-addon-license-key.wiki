**TAG: FOR DEVELOPER**

Available hooks for customization:

## action:addon_license_key_after_manage_page_{REFERENCE}

Used to display HTML content below the license key activation/deactivation panel in the manage page.
```php
add_action( 'addon_license_key_after_manage_page_'.$ref, 'my_action' );
```
Replace `$ref` with the namespace (in lowercase) for plugins or the word **theme** for themes.

## action:addon_license_key_after_not_found_page

Used to display HTML content below the not found page (when a plugin or theme reference is invalid).
```php
add_action( 'addon_license_key_after_not_found_page', 'my_action' );
```