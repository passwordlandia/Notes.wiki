In gcloud ports 25 and port 

To discuss packages assignment for clarification:
It's asking us to use the post install script to install all of our monitoring: NRPE, LogServ, or RSSlog, and SNMP for Cacti. And they all require configuration. We will notice that nrpe rsyslog require the IP address of the server. You can use public if you want to. One of the tricky ways we need to figure out is how to set IP'S. We have this post, run after, we can say rsyslog is always.22 or nagios is always.23 in our logs, or we can use DNS, or we can also make this build, part of your setup process. We can use sed in our build before we turn it into a package and distribute it. 

For our final we will build this package, and it will contain this REPO which will come first.
Our second one will be our repo server along with our Nagios can come up last. and Cacti and Rsyslog. As you spin up your servers from NTI-310, you are going to create a nagios config file, and scp it to the nagios server. You're also going to install monitoring package: the one we created. 

You are going to bring up an entire network under monitoring, trending, and service.

Generate you package, and then make sure that you have your repository server installed on all your 

We will create a repo server that has rpm generated. 

First step is that you're going to make your monitor script, the second step is bring up repo server, nagios, cacti, and rsyslog. As you bring up your servers, you are going to create nagios config, scp to nagios, installing monitoring package, and install your repos on all your servers.


We're going to use our cloud commands to spin up a repo server, a nagios server, a cacti server and an rsyslog server.
First build your repository server, so you can add your repo to each of these. You take with it the IP's of all of these servers over to your spec file. Which is living on your build server. You populate your IP addresses from step 1 into your spec file. Now that everything is pointed at the right thing, you then transfer your build RPM to your repo server. We do this with SSH keys or an NFS mount. We can put yum install NTI-320 into our startup scripts if we want. See pictures at this point to verify.

When you get into your spec file, you do a sed line for our allowed_hosts to point to the ip of the nagios server, and we need another one for our rsyslog server. You can vim/etc/nagios/nrpe.conf and vim /etc/rsyslog.conf, but remember to add your long echo line into your rpm. Our .spec file ill have that long line echo "*.info;mail.none;authpriv.none;cron.none   @10.128.0.7" >> /etc/rsyslog.conf && systemctl restart rsyslog.service
#Important: this should be the internal not external IP of the server.

She recommends we echo our spec file in, and then we


She reccommends to get our IP addresses, that we use the line 

ldapid$(.....) gives us the variable, so if we echo ldapid we get the output of our variable. and to get the ip from within there, it is sitting within the output, we use | awk line, and then enter it, and then echo the name of the variable.