The Cakephp Jasper Connection plugin makes a login request to the Jasperserver using the Login Service. The login service that allows authentication using this plugin return a session ID that is used with subsequent requests. By default the session ID has 5 minutes.

### Simple configuration
* Clone/Copy the files in this directory into app/Plugin/JasperHttpSocket
* Load the plugin by calling `CakePlugin::load('JasperHttpSocket');`
* Include the Jasper Http Socket component in your AppController.php:
 `public $components = array('JasperHttpSocket.JasperHttpSocket');`

### Simple integration into a controller

`var $connected = $this->JasperHttpSocket->connect($username, $password, $expire = null, $port = null);`

The `connect` method makes a login request to the Jasperserver using the Login Service API. You **should** specify a valid Jasperserver `username` and `password`. If `connect()` successfully runs, it will return TRUE. But this does not indicate whether the user accepted the cookie.

### Parameters
**$username:** The user ID used in Jasperserver.

**$password:** The user’s password used in Jasperserver.

**$expire:** The time the cookie expires. This is a Unix timestamp so is in number of seconds since the epoch. But you can use a string like `1 Day`, `5 Days` etc.

**$port:** The Jasperserver's port. It should be a string.

### Examples

```php
$connected = $this->JasperHttpSocket->connect('username', 'password');
```
Expire in 5 minutes by default.


```php
$connected = $this->JasperHttpSocket->connect('username', 'password', 3600);
```
Expire in 1 hour.

```php
$connected = $this->JasperHttpSocket->connect('username', 'password', '1 Day');
```
Expire in 1 day.

```php 
$connected = $this->JasperHttpSocket->connect('username', 'password', '5 Days', '8000');
```
Expire in 5 days and the jasperserver is listening to in the '8000'.


### Complete example
In the controller you can do something like this:
```php
public function print_report($params = array()){
    $connected = $this->JasperHttpSocket->connect('username', 'password');
    if($connected){
        $this->set("authorized", true);
        $this->set("report_params", $params);
    }else{
        $this->set("authorized", false);
    }
}
```

Otherwise, in the view `print_report.ctp` you can do something like:

```html
<?php if($authorized): ?>
    <a href="http://<host>:<port>/jasperserver/rest_v2/reports/<path/to/report>?params=<?php echo $report_params ?>">
        Print report
    </a>
<?php else: ?>
    Full authentication is required to access this resource!
<?php endif; ?>
```

### Extra configurations
This plugin provides configuration options you can use. For example, you can set the `port` and the `path` in your controller’s beforeFilter() method.

```php
<?php
App::uses('Controller', 'Controller');

class AppController extends Controller {
    function beforeFilter(){
        $this->JasperHttpSocket->path = '/jasperserver-pro/';
        $this->JasperHttpSocket->port = '3000';
    }
}
```