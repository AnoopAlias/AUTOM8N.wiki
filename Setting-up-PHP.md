PHP must be setup using https://github.com/phpbrew/phpbrew

You must add the fpm variant for the installation to work with nDeploy

eg:

root@cpanel1 [~]# phpbrew install 5.5.19 +default +mysql **+fpm**




