**TAG: FOR DEVELOPER**

A partially licensed product will allow you to determine which parts of your software will be restricted by a license key.

## Code Setup
Change the following `use` statement at the beginning of your [Main Class](https://www.wordpress-mvc.com/v1/main-class/):
```php
use WPMVC\Bridge;
```
Replace it with these lines:
```php
use WPMVC\Addons\LicenseKey\Traits\LicenseTrait;
use WPMVC\Addons\LicenseKey\Core\LicensedBridge as Bridge;
```
Then add the following line inside the main class:
```php
class Main extends Bridge
{
    use LicenseTrait;

    /********
    YOUR CODE HERE
    ********/
}
```

## Restricting access
Use main class' property `is_valid` to add restrictions in your code.

Sample within the main class:
```php
class Main extends Bridge
{
    public function init()
    {
        // Restricted hooks
        if ( $this->is_valid ) {
            $this->add_action('init', 'SampleController@init');
        }
        // Public hooks
        $this->add_action('init', 'SampleController@init2');
    }
}
```

Sample within the a controller:
```php
class SampleController extends Controller
{
    /**
     * @global Bridge $myproject Main class global variable.
     */
    public function example()
    {
        global $myproject;
        if ( $myproject->is_valid ) {
            // Access restricted code
        }
    }
}
```