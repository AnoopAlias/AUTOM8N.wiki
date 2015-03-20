
nDeploy-nginx is mated with a phusion passenger ruby gem .So we dont encourage unmanned upgrades and have therefore set enable=0 in the yum repository . The upgrade must be done manually by running the following commands

<pre> yum --enablerepo=ndeploy install nginx-nDeploy nDeploy </pre>

If you are using Phusion Passenger for Ruby/Python/Node support; run script below 

</pre> /usr/nginx/scripts/nginx-passenger-setup.sh </pre>

