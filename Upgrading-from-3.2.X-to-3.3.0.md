* Backup files and databases. 

* Download the latest version and unzip. 

* Delete the install folder that extracts from archive. 

* Modify the ```config.php``` file according to the original server settings. 

```php
define('ForumLanguage', 'zh-cn');//Language: 'zh-cn' or 'en'
define('DBHost', '127.0.0.1');
define('DBName', 'carbon');
define('DBUser', 'root');
define('DBPassword', '');
```

* All files uploaded to the server and cover the original files. 

* Modify the ```Version``` field of ```carbon_config``` table to ```3.3.0```