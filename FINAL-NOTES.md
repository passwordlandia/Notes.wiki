you will use python or bash to spin up your servers and your ldap clients need to point to your ldap servers you can look things up using getent host, it won't work on this but it will work on your other servers. It works, but this is special. Another way you can use it is gcloud compute instances list, you can't run it from a normal server b/c it doesn't have access to the gcloud tools via the map in the top right. You can use gcould compute instances list | grep postgres | awk 
'{print $4}' |tail -1

echo $ip will give you your ip. You have to set it first

to launch a startup script you would have to input a sed line from the local file, but if you would have to put the entire variables changed as needed after you get it.

Create a master script and files and then set it to find your scripts so it can run it.
Use sed -i "s/ipaddress/$ipaddress/g' myfile.sh (myfile.sh is your shell file.)

You could do your getrepo and set some variables at the top, and instead 

If you clone all of your startup scripts to your server, and then use the gcloud init files it'll allow you to startup all of your instances in an action populating a sed line for all of your ip addresses.

one option is to name the server- such as ldap=$(createserver -f (path/to/ldap/ | awk '{print $5}' | tail-1
or create server -f /path/to client


do gitclone of our repository
and everywhere in our repo where we have an ldapipaddress the LDAPIPADDRESS appears
LDAPIPADDRESS

as soon as we spin up our ldap server we create the variable within that has its address in it 
sed -i "s/LDAPIPADDRESS/$ldap/" **

The puzzle becomes what order do you need, I.E. your clients spinning up after your ldap server and your nfs servers. 

Try to do this just with the LDAP server and get it's IP address into a variable.

