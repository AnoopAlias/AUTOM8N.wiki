If you have successfully setup nDeploy .You mostly would have setup http://rvm.io/ correctly .Which is required for installing Ruby backends.

`root@cpanel1 [~]# type rvm|head -1`

`rvm is a function`

above shows rvm is setup correctly.

Install RUBY using command as example below

`root@cpanel1 [~]# rvm install 2.1.4`

Register the Ruby backend using the command

`root@cpanel1 [~]# /opt/nDeploy/scripts/update_backend.py RUBY ruby-2.1.4 /usr/local/rvm/wrappers/ruby-2.1.4/ruby`



## Need Help?
SysAlly.net provides paid installation of nDeploy and all its backends for USD 75/server which includes general support for upto 1 month from the date of availing of the service . Contact support@sysally.net .


