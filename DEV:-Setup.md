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
        'name'          => 'PRODUCT NAME'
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
        'log'           => get_wp_home_path() . './wpmvc/log',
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
        'log'           => get_wp_home_path() . './wpmvc/log',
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