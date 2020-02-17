* Network Management Lab - In this lab I worked on connecting a SNMP between nmon01 and the other devices. AD01 was the devices that was given SNMP and it was used to show packet connections between the two sources. Some terms that I would like to learn more about would be tcpdump, service status and packet connection.

* To set up ip connection make sure the device is on the LAN network, then type vi /etc/netplan/50-cloud-init.yaml to continue to the connection settings. By inputting the information with your own info you can set it how you want. Make sure to include renderer: networkd when setting this up.
Next, to install docker the following must be run. First the page needs to be curl with the command curl -fsSL https://get.docker.com/ | sh. Then a sudo user must be added under the group of docker so that the user has access to the docker commands. After that MariaDB or MySQL must be installed and a directory should be made for the program that will be running. It is important to remember that the command used below for the password should be the same for the docker password. 
docker run -e MYSQL_ROOT_PASSWORD=<password> -e MYSQL_DATABASE=wordpress --name wordpressdb -v "$PWD/database":/var/lib/mysql -d mariadb:latest

After that restart and run the docker and mariaDB services and input the following code. Make sure you change the password like before and this should start the wordpress once it is reset. The code is as followed:  
docker run -e WORDPRESS_DB_PASSWORD=<password> --name wordpress --link wordpressdb:mysql -p 80:80 -v "$PWD/html":/var/www/html -d wordpress


 