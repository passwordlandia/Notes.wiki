We have 4 install scripts. So far we have:

snmp for cacti, logserv, Repository servers, and NRPE, and we will turn this into one packaged script. called RPM Monitoring-client RPM

Instead of making this and this and this as an echo statement we could make this as an RPM package. You could gitclone your repository and copy the files over.

What are the components we need for an RPM? (Asked By Nicole.) (answer:) You need an RPM Build, Sources-source scripts in source tar.gz, and a .spec file, it's gonna say run scripts after install, and that's where we are gonna run snmp for cacti, logserv, nrpe, and repo server. probably other post-install packages would go in here.

Steps for writing the spec file.... ###This will be done on our build server which we already created.####

You do not need to venture this far, since we didn't really finish this portion, but below is all that we did.* *****For next class we will be creating our own NRPE plugins which can be found under https://github.com/nic-instruction/hello-nti-320/wiki/Create-an-NRPE-plugin ************

sudo su cd /root cd rpmbuild/ cd SPECS cp hello.spec startup.spec vim startup.spec
Change name: to "startup" change Summary: to "A collection of configuration changes" change Source0: Erase the entire line, make sure there is no Source0: line. Change %description to "This package contains customization for a monitoring server, a trending server, and a logserver on the nti320 network." without parenthesis. then remove on %build, %install, %clean, and %files all of the contents except the titles.

then we will enter in the %post section the post install scripts of snmp, and our build into it. eventually we will be putting our custom nrpe monitors into here.

So to try the script, use under %post, underneath touch/thisworked, put in the script

yum -y install net-snmp

systemctl enable snmpd systemctl start snmpd

yum -y install net-snmp-utils

And before you do anything else go to the URL line and add a line underneath it titled Source0: https://github.com/nic-instruction/NTI-320*

then exit out using esc: wq

######This is as far as we got.########



