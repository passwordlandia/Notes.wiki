5/23/18 

Todays Agenda: 

*How did the reading go?-Part-1
*Code Troubleshooting-Part-2 Go To 
*How to spin up your servers with expanded variables in bash-Part-3 Go To
*Work on/understand is this a Mail Server? Or DNS Server? or Load Balancer?-Part-4-Go To

Here is my code. We had to diffcheck each of our files.


THIS IS POSTGRES AND DJANGO TEST INSTANCE:

#!/bin/bash

yum install -y epel-release
yum install -y python-pip python-devel gcc postgresql-server postgresql-devel postgresql-contrib


postgresql-setup initdb
systemctl enable postgresql
systemctl start postgresql

cp /var/lib/pgsql/data/pg_hba.conf /var/lib/pgsql/data/pg_hba.conf.bak

sed -i 's/ident/md5/g' /var/lib/pgsql/data/pg_hba.conf

systemctl restart postgresql
systemctl enable postgresql

sudo su - postgres
psql

yum -y install wget

wget https://raw.githubusercontent.com/passwordlandia/ldap/master/sqlfile.sql

sudo -i -u postgres psql -U postgres -f sqlfile.sql

###You are done. If you want to test this environment, SSH into the server and type 
###sudo systemctl status postgresql###


######This next section is on a new server for Django. It is spun up after a successful above. This will be 
######done on a new server again to repeat. You would use centos7, http and https and micro.####

yum -y install pip
yum -y install python-pip
yum install -y pip install virtualenv
yum -y pip install --upgrade pip

mkdir /opt/myproject
cd /opt/myproject/

pip install virtualenv
virtualenv myprojectenv
source myprojectenv/bin/activate

pip install django psycopg2
django-admin.py startproject myproject .

yum -y install tree

cd myproject/
cd myproject/

settings_file_read = open("/opt/django/myproject/settings.py", "r+")
count = 0
remove_line = False
new_settings_file = ""
for line in settings_file_read:
    if "DATABASES = {" in line:
        remove_line = True
    if remove_line:
        if "{" in line:
            count = count + 1
        if "}" in line:
            count = count - 1
        settings_file_read.next()
        if count == 0:
            remove_line = False
    else:
        new_settings_file = new_settings_file + line
settings_file_read.close()
settings_file_write = open("/opt/django/myproject/settings.py", "w")
settings_file_write.write(new_settings_file)

python manage.py makemigrations
python manage.py migrate

source myprojectenv/bin/activate

python manage.py createsuperuser

python manage.py runserver 0.0.0.0:8000

http://server_domain_or_IP:8000

THIS DOES NOT WORK


HERE IS WHAT I SHOULD DO

START UP A SERVER WITH POSTGRES:
#!/bin/bash

yum install -y epel-release
yum update -y
yum install -y python-pip python-devel gcc postgresql-server postgresql-devel postgresql-contrib

postgresql-setup initdb
systemctl enable postgresql
systemctl start postgresql

cp /var/lib/pgsql/data/pg_hba.conf /var/lib/pgsql/data/pg_hba.conf.bak

sed -i 's/ident/md5/g' /var/lib/pgsql/data/pg_hba.conf

sudo systemctl enable postgresql
sudo systemctl restart postgresql

sudo yum install -y wget

wget https://raw.githubusercontent.com/passwordlandia/ldap/master/sqlfile.sql

sudo -i -u postgres psql -U postgres -f /sqlfile.sql

###You are done. If you want to test this environment, SSH into the server and type 
###sudo systemctl status postgresql####

yum -y install phpPgAdmin

setenforce 0

sed -i 's/Require local/Require all granted/g' /etc/httpd/conf.d/phpPgAdmin.conf

sed -i '/extra_login_security/ s/true/false/g' /etc/phpPgAdmin/config.inc.php

sudo -i -u postgres psql -U postgres -d template1 -c "ALTER USER postgres WITH PASSWORD 'postgres';"

sed -i '/^local/ s/peer/md5/g' /var/lib/pgsql/data/pg_hba.conf

service postgresql restart
systemctl enable httpd
systemctl start httpd

THIS WORKS...
YUM INSTALL IS CENTOS-BASIC BASH COMMANDS
YUM PIP INSTALL PYTHON IS THE WAY PYTHON INSTALLS ITS STUFF
THEN MAKE A SEPERATE DJANGO SERVER:

WITH THIS CODE

#!/bin/bash

yum install -y epel-release
yum update -y
yum install python-pip -y

pip install virtualenv
pip install --upgrade pip
yum install -y telnet

mkdir /opt/myproject
cd /opt/myproject

virtualenv myprojectenv

source myprojectenv/bin/activate
pip install django psycopg2

django-admin.py startproject myproject .

pip install wget




