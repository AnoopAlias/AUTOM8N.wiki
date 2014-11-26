cPanel redirects for URL's like /whm /cpanel etc - We have tried to support as much as possible by proxying these URL's to the apache backend .If something do not work file a bug and we will see if this can be fixed . Note that accessing the service using the ports like 2086,2087,2082,2083 ,2095,2096 etc will work just fine .

***

Logging and stats. - nginx as the frontend webserver will handle all logging to the correct domlogs .It is recommended that you comment out the CustomLog and TransferLog directives in apache vhost templates https://documentation.cpanel.net/display/EA/Custom+Templates and rebuild the httpd conf to prevent apache and nginx logging the same stuff here 

For example comment out using # the following in /var/cpanel/templates/apache2_2/vhost.include
   ` CustomLog [% serverroot %]/domlogs/[% wildcard_safe(vhost.log_servername) %] combined`
    `TransferLog [% serverroot %]/domlogs/[% wildcard_safe(vhost.log_servername) %]`
 `CustomLog [% serverroot %]/domlogs/[% wildcard_safe(vhost.log_servername) %]-bytes_log "%{%s}t %I .\n%{%s}t %O ."`


The usage and stats reported by cpanel may not work as expected for web traffic as nginx log format cannot be made same as apache . We have added a custom log format to awstats which may help here .All other stats programs may not work correctly .So it is recommended to set awstats as the default stats program 


***

For the PROXY backend . nginx supplies the realip in the **X-Real-IP** header . You must install mod_rpaf or mod_remoteip in apache2.2 and apache2.4 so that some applications work correctly . Setting up and maintaing these modules in apache is a task that must be handled by the sysadmin .


***

## Need Help?
SysAlly.net provides paid installation of nDeploy and all its backends for USD 75/server which includes general support for upto 1 month from the date of availing of the service . Contact support@sysally.net .
