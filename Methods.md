# set
inserts a value into a key:
```php
$config->set('foo', 'bar');
```
That will add the following to the config array:
```
Array
(
    [foo] => bar
)
```

To set nested config values, you can use dots to seperate keys:
```php
$config->set('app.server.port', 444);
```
That will add the following to the config array:
```
Array
(
  [app] => Array
    (
      [server] => Array
        (
          [port] => 444
        )
    )
)
```

&nbsp;  
&nbsp;  

# get
returns the value for a given key:
```php
$config->get('foo'); // bar
```

To access nested config values, you can use dots to seperate keys:
```php
$fontlist = $config->get('app.server'); // Array
$fontfile = $config->get('app.server.port'); // 444
```

You can optionally specify a fallback value in case the desired key is not present:
```
$config->get('app.server.port', '8080');
```

To retrieve the whole configuration, just call get without arguments:
```
$config->get();
```

&nbsp;  
&nbsp;  

# has
checks wether a setting exists or not
```php
$config->has('app.server.port'); // true
```

&nbsp;  
&nbsp;  

# erase
removes a key from the settings
```php
$config->erase('app.server.port');
```

&nbsp;  
&nbsp;  

# add
Adds another array to the configuration. The data is merged, which means that keys with the same name will overwrite previously existing ones. Maybe a possibility to insert them with changed names should be implemented here? 
```php
$config->add(file_get_contents('another.json'));
```

&nbsp;  
&nbsp;  

# __tostring
returns the complete data serialized:
```php
echo unserialize($config); // Array
```