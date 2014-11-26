There are 2 ways to setup ColdFusion supported by nDeploy 

1. Using Tomcat (not preferred)

This is the simplest method . Install the railo bundled with tomcat **Railo Server with Tomcat 7**
from http://www.getrailo.org/index.cfm/download/

Register the backend with backend_name **railo_tomcat** as type PROXY and path 8888 (this is default port for the above installer!)
eg:

`root@cpanel1 [~]# /opt/nDeploy/scripts/update_backend.py PROXY railo_tomcat 8888`



The downside of using the above setup is that nDeploy would restart tomcat for any changes by a user to his preference using railo_tomcat . This is not recommended for shared hosting as changes made by users will cause restart of all tomcat webapps/hosts . This is useful in a private vps where sysadmins want easy railo setup 


***

2. Using Caucho resin (Recommended) 

Resin or Resin Pro is supported . Resin has a watchdog that helps to dynamically add/remove webapps without restart 

Install resin or resin pro and deploy railo war to the ROOT context and add it as a servelet loaded by default in all webapps

Register the backend using the backend_name as **railo_resin** with type as PROXY and port as 8080 ( default on a resin installation)

`root@cpanel1 [~]# /opt/nDeploy/scripts/update_backend.py PROXY railo_resin 8080`


Note that the port in the above 2 methods can change according to the port setup in tomcat or resin .But the backend_name must be either railo_tomcat or railo_resin for nDeploy to correctly work.

Also note that the application servers( tomcat/resin) must work as root or nobody .Resin defaults to user resin which must be changed to nobody.

All webapps will run under the same user so CloudLinux etc may not be able to limit per user usage . 

Java app servers need considerable memory and processing power to work .If you plan to provide ColdFusion hosting ;we suggest you setup a server with enough hardware resources .


***


## Need Help?
SysAlly.net provides paid installation of nDeploy and all its backends for USD 75/server which includes general support for upto 1 month from the date of availing of the service . Contact support@sysally.net .

