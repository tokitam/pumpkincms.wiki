* Install PumpkinCMS

```
$ git clone https://github.com/tokitam/pumpkincms.git
$ cd pumpkincms 
$ chmod 777 app/cache app/log app/upload
$ cd app/config
$ cp config.sample.php config.php
$ cp define.sample.php define.php
$ cat sql | mysql -uxxxx -p xxxxxxxx pumpkincms

Please look pumpkincms dir in the browser!
```