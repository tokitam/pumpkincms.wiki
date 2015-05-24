# Install PumpkinCMS

Requreied
- apache httpd / enginx, rewirte module
- PHP 5.3 or lator, GD library
- MySQL 5.0 or lator / PostgreSQL / SQLite 3


```
$ git clone https://github.com/tokitam/pumpkincms.git
$ cd pumpkincms 
$ chmod 777 app/cache app/log app/upload
$ cd app/config
$ cp config.sample.php config.php
$ cp define.sample.php define.php
   [ edit config.php ]
$ cd ../..

$ mysqladmin create pumpkincmsdb -uxxxx -p --default-character-set=utf8
Enter password:
$ cat sql | mysql -uxxxx -p xxxxxxxx pumpkincmsdb

$ cd ../..
$ php external/input_admin_user.php


```
 ===================
 Welcome PumpkinCMS!
 ===================

ADMIN MAIL:yamada@example.com
ADMIN ID:yamada
ADMIN PASSWORD:xxxxxxxx
Excute this SQL to admin user
-----------------
INSERT INTO  `xzqb_user_user` (  `id` , `site_id` , `name` , `password` ,`email` ,  `auth` , `type` , `reg_time` ,`reg_user`   ) VALUES (  NULL ,  '1',  'yamada',  'bcf22dfc6fb76b7366b1f1675baf2332a0e6a7ce',  'yamada@example.com',  '1',  '0',  '1432447672',  '1');
-----------------

```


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