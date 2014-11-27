nDeploy requires a cPanel installed server with a fairly newer version (preferably the latest release/stable version) of cPanel. 

1.Install EPEL repository from https://fedoraproject.org/wiki/EPEL .

2.Download nDeploy rpm from http://rpm.piserve.com/ .This is architecture independant . Download nginx-nDeploy rpm from the same location ; this time it should be the one matching your system architecture . For eg: for x86_64 you should download nginx-nDeploy-{version}.el6.x86_64.rpm

3.Install nginx-nDeploy rpm first using the command rpm -ivh after that install nDeploy .

Note that you must be **root** before doing this .Do not use sudo as this may interfere in setting up some environment variables required for nDeploy to work

_**Do not start any daemons now; it will be done by the setup script below**_

4. As root user run the following script `/opt/nDeploy/scripts/cpanel-nDeploy-setup.sh enable `

you can disable the plugin using the command `/opt/nDeploy/scripts/cpanel-nDeploy-setup.sh disable`  anytime 

5.If all goes well ..the plugin should be ready to use . Configure the different backends (PROXY ,PHP,RUBY,PYTHON,NODEJS,COLDFUSION) for providing the users with backend choices. Note that configuring different backends may require sysadmin expertise and some of the backends may need considerable resources like CPU/RAM etc to work correctly 

Contact support@sysally.net for paid Installation or maintenance support 