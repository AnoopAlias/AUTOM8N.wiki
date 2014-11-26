PHP must be setup using https://github.com/phpbrew/phpbrew

You must add the **fpm** variant for the installation to work with nDeploy

eg:

`root@cpanel1 [~]# phpbrew install 5.5.19 +default +mysql +fpm`

Once the required version or versions are installed; you must register them with nDeploy.

For eg to register php-5.5.19 ;installed above I used the command

`root@cpanel1 [~]# /opt/nDeploy/scripts/update_backend.py PHP php-5.5.19 /usr/local/phpbrew/php/php-5.5.19`


You do not need to manually start the php-fpm daemon. Use the startup script and nDeploy will start all registered backends for you

`root@cpanel1 [~]# /etc/init.d/ndeploy_backends restart`


## Need Help?
SysAlly.net provides paid installation of nDeploy and all its backends for USD 75/server which includes general support for upto 1 month from the date of availing of the service . Contact support@sysally.net .




