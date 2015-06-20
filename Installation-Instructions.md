nDeploy requires cPanel 11.46+ and works with paper_lantern and x3 themes 

1.Install EPEL repository from https://fedoraproject.org/wiki/EPEL .
<pre>rpm -ivh http://mirrors.isu.net.sa/pub/fedora/fedora-epel/6/i386/epel-release-6-8.noarch.rpm</pre>

2.<pre>yum install http://rpm.piserve.com/nDeploy-release-centos-1.0-1.noarch.rpm</pre>

3.<pre> yum --enablerepo=ndeploy install nginx-nDeploy nDeploy </pre>

**OPTIONAL** 4. If you wish to enable Phusion Passenger which is needed for Ruby/Python/Node support run
<pre> /usr/nginx/scripts/nginx-passenger-setup.sh </pre>


5.As root user run the following script 

<pre> /opt/nDeploy/scripts/cpanel-nDeploy-setup.sh enable </pre>

you can disable the plugin without uninstalling using the command anytime 

<pre> /opt/nDeploy/scripts/cpanel-nDeploy-setup.sh disable </pre>

***
Plugin is now ready to use and shows up as <pre>nginX >> nDeploy </pre> under each cPanel account .There is no control under WHM .Each user panel has nginX web server selection control

***

5.. Configure the different backends (PROXY ,PHP,RUBY,PYTHON,NODEJS,COLDFUSION) for providing the users with backend choices. Note that configuring different backends may require sysadmin expertise and some of the backends may need considerable resources like CPU/RAM etc to work correctly 

Contact support@sysally.net for paid Installation or maintenance support 