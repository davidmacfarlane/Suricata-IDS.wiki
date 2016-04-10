Welcome to the Suricata-IDS wiki!

Suricata – IPS
David Macfarlane
Abertay University
March 2016
Pre-installation requirements

Before you can successfully install a stable, working version of Suricata you will first need to run the command shown below and this will install all files needed to complete the installation.

sudo apt-get -y install libpcre3 libpcre3-dbg libpcre3-dev \ build-essential autoconf automake libtool libpcap-dev libnet1-dev \ libyaml-0-2 libyaml-dev zlib1g zlib1g-dev libcap-ng-dev libcap-ng0 \ make libmagic-dev libjansson-dev libjansson4 pkg-config  
In default mode Suricata originally works in Intrusion Detection mode (an IDS). As you wish for Suricata to run in IPS mode the command bellow must be entered into the terminal. 

sudo apt-get -y install libnetfilter-queue-dev libnetfilter-queue1 libnfnetlink-dev libnfnetlink0  
Suricata

To download Suricata and install the IDPS please enter the commands below and this will build and unpack the file that you previously download.

VER=3.0 wget "http://www.openinfosecfoundation.org/download/suricata-$VER.tar.gz"  tar -xvzf "suricata-$VER.tar.gz"  cd "suricata-$VER"   

You must now compile and install Suricata. (IPS mode)
./configure --enable-nfqueue --prefix=/usr --sysconfdir=/etc --localstatedir=/var  After performing this command, follow on with the commands shown below in order to complete the installation 

./configure --prefix=/usr --sysconfdir=/etc --localstatedir=/var make sudo make install sudo ldconfig
(Basic setup of Suricata In IDS Mode)

The first step in setting up Suricata is creating a directory for Suricata to store all of its log information in. To do this you must enter the command shown below.

sudo mkdir /var/log/suricata

You must also make a directory to store all of Suricata’s configuration files
.
sudo mkdir /etc/suricata

The next step is to copy Suricata’s configuration files to the folder just created. To do this you must enter the commands shown below.

sudo cp classification.config /etc/suricata sudo cp reference.config /etc/suricata sudo cp suricata.yaml /etc/suricata  
Setting variables:

First, ensure that the variables are correct. You will need to set the IP addresses of your local home network and set the external network to !$HOME_NET. Doing this will treat every IP address, except for the HOME_NET address, as external addresses and will allow Suricata to monitor the traffic.

Finally, set the host-operating syste-policy to your needs.

windows:[]  bsd: []   bsd-right: []   old-linux: []  linux: [10.0.0.0/8, 192.168.1.0/24, "3457:5493:6241:4958:E000:0000:0000:0000"]   old-solaris: []   solaris: ["::1"]   hpux10: []   hpux11: []  

 
Rule set management and download:

To allow the configuration of the rule management with the Oinkmaster rule set you must download the most recent version at : http://rules.emergingthreats.net/open/suricata/. Store these rules in your Suricata/rules folder as this is where Suricata selects its rules lists from on start up.
Interface cards:

To see what interface cards are available, type:

ifconfig  
To start Suricata you must start the software and select the interface for it to listen from. 
In this case, you are setting Suricata to listen on Eth0. You can set this to suit your business’ needs or personal needs.

sudo suricata -c /etc/suricata/suricata.yaml -i eth0 --init-errors-fatal  
To ensure that the IPS is working correctly, use the following commands to navigate to the directory, which is where the logs are stored and then view them accordingly. 
These commands will allow you to view your logs and search through all traffic.

cd /var/log/suricata  
Next:

tail http.log  
And:

tail -n 50 stats.log  
To allow for real time updates on the information, use the -f option on the command. This will be seen as followed:

tail -f http.log stats.log


Install Barnyard/ MySQL

Suricata uses many resources when writing alerts and events in the form of readable format. To reduce the load for Suricata, use Bardyard2 to do this for you. Barnyard2 will convert Suricata unified2 alerts into readable format and will then store this data into your database that will be covered and explained later in this guide.

First you must install all of the pre-requisites that Barnyard needs to function, similar to that you did with Suricata, shown below.

sudo apt-get install –y mysql-server libmysqlclient-dev mysql-client autoconf libtool

After you have completed this step you will be prompted to input a password that will be used for the Mysql password root. There will be a second password created later on for the Suricata database and it is recommended that you do not get these two passwords mixed up by writing them down.

Now edit the Suricata .conf file to configure the file, meaning that alerts are outputted into a binary format allowing Barnyard2 to manage them and add them to the database. This step is shown below.

nano /etc/Suricata/Suricata.conf

After line 521 in the configuration add:
output unified: filename Suricata.u2, limit 128

After you have done this, save the configuration, as you will now begin to configure Barnyard2, as seen below. 
cd ~/Suricata_downloads
wget https://github.com/firnsby/barnyard2/archive/7254c24702392288fe6be948f88afb74040f6dc9.tar.gz -O barnyard2-2-1.14-336.tar.gz
tar zxvf barnyard2-2-1.14-336.tar.gz
mv barnyard2-7254c24702392288fe6be948f88afb

Next, update the shared libraries and give Barnyard2 root privileges the dnet.h library.

sudo ln –s /usr/include/dumbnet.h /usr/include/dnet.h
sudo ldconfig	

The next step is to run one of the two following commands, dependant on if you are using a 32bit or the 64bit version of Ubuntu 12.04, to configure the MYsQL library.

32bit:  ./configure –with-mysql –with-mysql-libraries=/usr/lib/1386-linux-gnu
64bit: ./configure –with-mysql –with-mysql-libraries=/usr/lib/x86_64-linux-gnu

Now finish the Barnyard2 installation by following the commands below.

sudo make
sudo make install

Now that you have successfully installed Barnyard2 you must copy its configuration files to the correct folder, as done with Suricata earlier in the guide.

cd ~/Suricata_downloads/barnyard2-2-1.14-336
sudo cp etc/barnyard2.conf /etc/Suricata

Now create the Barnyard2 folder. It will not be used, however if you do not create this folder you will encounter errors later on in the installation process.

sudo mkdir /var/log/barnyard2
sudo chown Suricata:Suricata /var/log/barnyard2
sudo touch /var/log/Suricata/barnyard2.waldo
sudo chown Suricata:Suricata /var/log/Suricata/barnyard2.waldo

Now Barnyard2 is fully installed with all pre-requisites, configuration files have been copied and access has been granted to the Suricata user account, the next step is to create the Suricata database for alerts and events to be stored in.

When running Mysql you will be prompted to enter the password, which you will remember you setup earlier. Also, during this step is when you will create the additional Suricata database password.

mysql –u root –p ##enter password when prompted
create database Suricata;
use Suricata;
source ~/Suricata_downloads/barnyard2-2-1.14.336/schemas/create_mysql
CREATE USER ‘Suricata’@’localhost’ IDENTIFIED BY ‘enter your Suricata password’;
grant create, insert, select, delete, update on Suricata.* to ‘Suricata’@’localhost’;
exit

Your password should now show in the Barnyard2 .conf file in readable text format and it is now necessary to set permissions on this to ensure no-one but yourself can view this.

sudo chmod o-r /etc/Suricata/barnyard2.conf

This final step is connecting barnyard2 and the Mysql database together to allow it to document all of suricatas alerts. Edit the following Lines to the end of the document then save this document:

nano /etc/Suricata/ barnyard2.conf

output database: log, mysql, user=Suricata password=Suricata database password dbname=Suricata host=localhost

Next, perform a test to establish whether of not Suricata is running correctly. 
Do this by starting up Suricata and then send a simple ping request from another machine on your network.

sudo ln /usr/local/bin/Suricata –q –u Suricata –g Suricata –c /etc/Suricata/Suricata.conf –I eth0

(To stop Suricata running push ctrl + c)

You can now move to /var/log/Suricata where you should see a new log file that has been produced due to the ping/ICMP request that you have just sent over the network. 
If these files have been stored then Barnyard2 is functioning correctly and Suricata is storing alerts as it should be.

The very last step that you will be required to perform with Barnyard will be checking to see if Barnyard2 is writing alert logs in the MYSQL database table. 
To do this you must perfrom the command below where you will be prompted for your password.

mysql –u Suricata –p –D Suricata –e “select count(*) from event”

If everything is working correctly you will see an image which resembles the one shown bellow.

 
At this stage in the process you now have a working Network Intrusion Detection System (NIDS) that is using Barnyard2 to convert its log files to a readable format as well as then storing them within the MYsql database to allow you to easily manage all the data.
Base

You are going to use Base as your web based GUI management system for Suricata. There are many different options, however this guide will be using and explaining the use of Base.

As with Barnyard2 and Suricata, pre-requisites must be installed before any installation or use of Base. To do this, follow the commands given below.

sudo apt-get install -y apache2 libapache2-mod-php5 php5 php5-mysql php5-common php5-gd php5-cli php-pear

Another pre-requisite that will be needed is pear Image Graph

sudo pear install –f Image_Graph
 
The last pre-requisite that you must install before Base is able to be installed is shown below.

cd ~/Suricata_downloads
wget http://sourceforge.net/projects/adodb/files/adobd-php5-only/adodb518a..tgz/download -O adodb518.tgz
tar –zxvf base-1.4.5.tar.gz	

You must now copy a set of owners and rights/permissions of the base configuration files and edit the base configuration so that it matches up with the Suricata system. To do this, follow the steps given below.

sudo mv base-1.4.5 /var/www/base/
cd /var/www/base
sudo cp base_conf.php.dist base_conf.php
sudo chown –R www-data:www-data /var/www/base
sudo chmod o-r /var/www/base/base_conf.php
nano /var/www/base/base_conf.php



Next, edit the following lines in the Base Configuration file.

#Line 50 to:    $BASE_urlpath = '/base';            
#Line 80 to:    $DBlib_path = '/var/adodb/';        
#Line 102 to:  $alert_dbname   = 'Suricata';          
    $alert_host     = 'localhost';
    $alert_port     = '';
    $alert_user     = 'Suricata';
#Line 106 edit to: $alert_password = 'MYSQLPASSWORD'; 

When all of these settings have been edited you must restart apache2 by using the following command.

sudo service apache2 restart

Everything should now be installed and working correctly and if the steps have been followed correctly you will have a working Suricata IPS displaying all of its traffic and alerts on a Base web interface. 
If the system is showing ICMP alerts, like the alerts being shown in the image below, then the system is fully operational.



CONGRATULATIONS, you now have a working Network Intrusion Detection System and a web Base interface to view and manage all alerts.
