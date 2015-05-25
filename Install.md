# Install PumpkinCMS

Requreied
- apache httpd / enginx, rewirte module
- PHP 5.3 or lator, GD library
- MySQL 5.0 or lator / PostgreSQL / SQLite 3


```
$ git clone https://github.com/tokitam/pumpkincms.git
$ cd pumpkincms 
$ chmod 777 app/cache app/log app/upload public/image
$ cd app/config
$ cp config.sample.php config.php
$ cp default.sample.php default.php
   [ edit config.php ]
$ cd ../..

$ mysqladmin create pumpkincmsdb -uxxxx -p --default-character-set=utf8
Enter password:
$ cat resource/sql/mysql.sql | mysql -uxxxx -p xxxxxxxx pumpkincmsdb

$ cd ../..
$ php external/input_admin_user.php
   [ execute insert sql ]

Please look pumpkincms dir in the browser!*
```


tree
```
pumpkincms
|--LICENSE
|--README.md
|--app
|  |--cache  [777]
|  |--config
|  |--layout
|  |--log    [777]
|  |--module
|  |--upload [777]
|--external
|--public
|  |--image  [777]
|--resource
|--system
```