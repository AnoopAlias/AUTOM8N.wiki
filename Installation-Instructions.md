nDeploy requires a cPanel installed server with a fairly newer version (preferably the latest release/stable version) of cPanel. 

1.Install EPEL repository from https://fedoraproject.org/wiki/EPEL .

2.Install nDeploy repository using command `rpm -ivh http://rpm.piserve.com/nDeploy-release-centos-1.0-el6.noarch.rpm`

3.Install nDeploy and nDeploy-nginx using `yum install nDeploy nginx-nDeploy`

_**Do not start any daemons now; it will be done by the setup script below**_

4. As root user run the following script `/opt/nDeploy/scripts/cpanel-nDeploy-setup.sh enable `

The setup script will install rvm and the passenger gem which is required for the nDeploy-nginx to start .If the setup fails for any reason; you can disable the plugin using the command `/opt/nDeploy/scripts/cpanel-nDeploy-setup.sh disable` until a sysadmin can look into this issue further.

5.If all goes well ..the plugin should be ready to use . Configure the different backends (PROXY ,PHP,RUBY,PYTHON,NODEJS,COLDFUSION) for providing the users with backend choices. Note that configuring different backends may require sysadmin expertise and some of the backends may need considerable resources like CPU/RAM etc to work correctly 

Contact support@sysally.net for paid Installation or maintenance support 