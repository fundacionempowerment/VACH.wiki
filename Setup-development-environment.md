_This document contains steps to setup a development environment in a Ubuntu box_

* Create an personal account in [GitHub](https://github.com)

* Fork VACH repository following this instructions in [this page](https://help.github.com/articles/fork-a-repo/)

* Open a terminal window and download VACH's repository running

```
git clone https://github.com/[your GitHub account]/VACH.git
cd VACH
git checkout develop
```

* Download required development packages from Ubuntu repositories

`sudo apt-get install php5 mysql-server git php5-mcrypt php5-mysql php5-curl`

* Download Composer to development folder

```
php -r "readfile('https://getcomposer.org/installer');" | php
```

* Add `export PATH="~/.composer/vendor/bin:$PATH"` to `~/.bachrc` file and restart your terminal window.

* Let Composer to download php packages

```
php composer.phar global require "fxp/composer-asset-plugin:~1.0.0" "codeception/codeception=2.0.*" "codeception/specify=*" "codeception/verify=*"
php composer.phar update
```

*Note: while downloading Composer's packages, it's going to ask you to create a github token. Follow its instructions.*

* Copy the files `*.sample.php` in `VACH/config` folder to `*.php`.

* Open the file `VACH/config/web.php` and set `cookieValidationKey` to any random secret string.

* In your preferred MySQL client run these queries

```
CREATE SCHEMA `VACH_development` DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
CREATE SCHEMA `VACH_test` DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
CREATE USER 'VACH'@'localhost';
GRANT ALL PRIVILEGES ON VACH_development.* TO 'VACH'@'localhost';
GRANT ALL PRIVILEGES ON VACH_test.* TO 'VACH'@'localhost';
```

* Change to `VACH` folder, and run `./yii migrate`

* Change to `VACH/tests` folder, and run `codecept build`

* Start a new terminal window or tab, change to `VACH/web` folder, and run `php -S localhost:8080`

* Change to `VACH/tests` folder, and run `codecept run`

* In your web browse, go to `http://localhost:8080`

* Done