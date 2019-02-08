**TAG: FOR DEVELOPER**

This **addon** will transforms your Wordpress MVC project into a licensed product in seconds.

## Requirements
* Wordpress MVC >= 1.0.0

## Composer
Download the addon to your project using composer command:
```bash
composer require 10quality/wpmvc-addon-license-key
```

## Configuration

### Addon list
At your project's configuration file `app\config\app.php`, add this to the addons list:
```php
    'addons' => [
        'WPMVC\Addons\Updater\UpdaterAddon',
        'WPMVC\Addons\LicenseKey\LicenseKeyAddon',
    ],
```

### License Keys API
At your project's configuration file `app\config\app.php`, add these new settings:
```php
    'license_api' => [
        'name'          => 'PRODUCT NAME',
        'url'           => 'http://your-store.com/wp-admin/admin-ajax.php',
        'store_code'    => 'YOUR STORE CODE',
        'sku'           => 'PRODUCT SKU',
        'frequency'     => null,
        'option_name'   => 'WORDPRESS OPTION NAME OF CHOICE'
    ],
```

Make sure to replace the values from the configuration above with those provided by your API.

Leave *frequency* as `null` for daily validations ([read more](https://github.com/10quality/license-keys-php-client/wiki/Endpoint:-Activate#validation-frequency) about frequency options).

### On plugins
If using this addon on plugins. Make sure to add the `base_file` setting in the paths list, like this:
```php
    'paths' => [

        'base'          => __DIR__ . '/../',
        'controllers'   => __DIR__ . '/../Controllers/',
        'views'         => __DIR__ . '/../../assets/views/',
        'log'           => WP_CONTENT . '/wpmvc/log',
        'base_file'     => 'your-plugin-folder-name/plugin.php',

    ],
```

### For automatic updates
Make sure to add the `root_folder` of your project in the paths list, like this:
```php
    'paths' => [

        'base'          => __DIR__ . '/../',
        'controllers'   => __DIR__ . '/../Controllers/',
        'views'         => __DIR__ . '/../../assets/views/',
        'log'           => WP_CONTENT . '/wpmvc/log',
        'root_folder'   => 'your-projects-folder-name',

    ],
```
If your project is located at `wp-content/plugins/my-plugin` the root folder would be `my-plugin`. If your project is located at `wp-content/themes/my-theme` the root folder would be `my-theme`. See [details](https://github.com/10quality/wpmvc-addon-updater/wiki/Setup).

At your project's configuration file `app\config\app.php`, add these new settings:
```php
    'updater' => [
        'option'   => 'WORDPRESS OPTION NAME'
    ],
```
This option will be set to `true` when updated. Name it with a unique name.

### Connection retries

This addon allows for validation retries against the API in case of connection to server failed.

At your project's configuration file `app\config\app.php`, add these new settings:
```php
    'license_api' => [
        'name'          => 'PRODUCT NAME'
        'url'           => 'http://your-store.com/wp-admin/admin-ajax.php',
        'store_code'    => 'YOUR STORE CODE',
        'sku'           => 'PRODUCT SKU',
        'frequency'     => null,
        'option_name'   => 'WORDPRESS OPTION NAME OF CHOICE'

        'allow_retry'    => 0,
        'retry_attempts' => 3,
        'retry_frequency' => '+30 minute',
    ],
```

By default retries are turned on, set to `2` attempts on a `+1 hour` frequency.

### Renew and extend notifications

------------
**THIS FEATURE IS ONLY AVAILABLE WITH THE [EXTENDED PLUGIN](https://www.10quality.com/product/woocommerce-license-keys/).**
------------

To add Wordpress notices notifying the expiry of the product, at your project's configuration file `app\config\app.php`, add these new settings:
```php
    'license_notices' => [
        'enabled'           => true,
        'cart_url'          => 'http://localhost/wordpress/cart/',
        'extend_interval'   => '-1 month',
    ],
```

You can turn on/off the notices with the `enabled` flag, the `cart_url` should be the url pointing to your cart and the `extend_interval` should indicate the interval in which the extend notice should be come visible.

`extend_interval` with value set to `-1 month` will display the notice 1 month prior expiring.
`extend_interval` with value set to `-15 day` will display the notice 15 days prior expiring.

### Language files

Requires the `root_folder` to be setup.