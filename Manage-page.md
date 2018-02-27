This addon will provide your project with a wordpress **manage page** so your users can manage their license key activations.

![Manage page](https://image.ibb.co/iwi7iH/license_key_input_sample.jpg)

## On themes
This addon will hook into the *Appearance* dashboard menu to add a new submenu called "License Key". Your customers their manage his license key from here.

### Get link
```php
admin_url( '/themes.php?page=addon-manage-license-key&ref=theme' );
```
## On plugins
This addon will hook into your plugin's action links (if the `base_file` is configured). Your customers will manage their license key from here.

### Get link
```php
admin_url( admin_url( '/admin.php?page=addon-manage-license-key&ref={namespace}' ) );
```
Replace `{namespace}` with your plugin's namespace (all characters in lowercase).