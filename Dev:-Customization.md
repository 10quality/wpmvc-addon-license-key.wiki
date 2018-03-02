## Update notices

![Custom update notice](https://www.10quality.com/wp-content/uploads/2018/03/addon-license-key-custom-updater.jpg)

Create the following view using ayuco:
```bash
php ayuco create view:admin.update-notice
```

And create your own custom update notice. Make sure to echo the updater button:
```php
$main->addon_updater_button(
    $license_key->data->downloadable->url,
    'button-primary'
);
```