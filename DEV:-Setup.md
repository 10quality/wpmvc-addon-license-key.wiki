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
        'root_folder'   => 'your-plugin-folder-name',

    ],
```

### For automatic updates
The addon will automatically process your updates if your license key product includes the downloadable information in your API.

The following are OPTIONAL settings that you can add in your the configuration file:

```php
    'updater' => [
        'icon_asset'     => 'img/icon.php',
        'change_log_url' => 'http://your-domain.com/change-log-web-page/',
    ],
```

The `icon_asset` is the relative path where the icon is located within the `/assets` folder (supported formats are PNG, JPG and SVG). The `change_log_url` is the external URL where you keep track of changes or other project information.

### API Handler
By default "**WP Ajax**" will be used as the handler. To change this, simply specify it at the `license_api` configurations, like in the following example:

```php
    'license_api' => [
        'name'          => 'PRODUCT NAME'
        'url'           => 'http://your-store.com',
        'store_code'    => 'YOUR STORE CODE',
        'option_name'   => 'WORDPRESS OPTION NAME OF CHOICE'
        'handler'       => 'wp_rest',
    ],
```

#### Wordpress REST API

At the `license_api` configuration settings, set the handler as `wp_rest` and make sure the `url` is your base domain url (without `/wp-admin/admin-ajax.php`).

------------
### Access Token
**THIS FEATURE IS ONLY AVAILABLE WITH THE [EXTENDED PLUGIN](https://www.10quality.com/product/woocommerce-license-keys/).**
------------

To enable the access token authorization flow, simply specify it at the `license_api` configurations using the `use_token` setting, like in the following example:

```php
    'license_api' => [
        'name'          => 'PRODUCT NAME'
        'url'           => 'http://your-store.com',
        'store_code'    => 'YOUR STORE CODE',
        'option_name'   => 'WORDPRESS OPTION NAME OF CHOICE'
        'handler'       => 'wp_rest',
        'use_token'     => true,
    ],
```

------------
### Renew and extend notifications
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

You can turn on/off the notices with the `enabled` flag, the `cart_url` should be the url pointing to your cart and the `extend_interval` should indicate the interval in which the extended notice should become visible.

`extend_interval` with value set to `-1 month` will display the notice 1 month prior expiring.
`extend_interval` with value set to `-15 day` will display the notice 15 days prior expiring.

### Language files

Requires the `root_folder` to be setup.