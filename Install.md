* Install PumpkinCMS

```
$ git clone https://github.com/tokitam/pumpkincms.git
$ cd pumpkincms 
$ chmod 777 app/cache app/log app/upload
$ cd app/config
$ cp config.sample.php config.php
$ cp define.sample.php define.php

$ mysqladmin create pumpkincmsdb -uxxxx -p --default-character-set=utf8
Enter password:
$ cat sql | mysql -uxxxx -p xxxxxxxx pumpkincmsdb

Please look pumpkincms dir in the browser!
```