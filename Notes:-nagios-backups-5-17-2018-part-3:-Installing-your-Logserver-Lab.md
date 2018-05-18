Our syslog is there by default. issue the following commands.

vi /etc/rsyslog.conf # (uncomment TCP and UDP available ports)

systemctl restart rsyslog.service

yum install net-tools

netstat -antup | grep 514 # make sure service is listening # still need to secure log server

There are 4 lines to uncomment for this. 514 is the port of our syslog and we are checking to see if anything is listening on our syslog service. That's how we verify that it's up and running.

The next step is to type in the echo command on a client. Using the echo:

echo "*.info;mail.none;authpriv.none;cron.none @$ipoflogserver" >> /etc/rsyslog.conf && systemctl restart rsyslog.service

To test go to your LogServer and issue the command

tail -F /var/log/messages

And to verify it is working, restart a service something on your client like systemctl restart or something. And check to see if anything is populating on your logserver. It's best to make sure that each server is up side by side to check changes.

Then you want to add your echo statement to all of your scripts prior to turning in the lab assignment in order to complete the homework due.

click here to link to my final page of notes

https://github.com/passwordlandia/Notes/wiki/Notes:-nagios-backups-5-17-2018-part-4:-RPM-comments,-and-Writing-a-Spec-File-Intro.