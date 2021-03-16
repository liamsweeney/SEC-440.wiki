# Web Application and Database Redundancy Using Mediawiki
For this project we were provided 3 new ubuntu servers, of these I used u1 and u2 as the load balanced and redundant databases. I gave u1 an IP address of 10.0.5.20 and u2 the address 10.0.5.21 and assigned both servers to the LAN network with the proper addressing for internet and DNS resolution. The haproxy servers previously setup should already be setup to load balance for the two new servers.

## Mediawiki Configuration
 On both the databases run the below commands:

champuser@ubuntu:~$ sudo -i

root@ubuntu:~# apt-get install apache2 mysql-server php php-mysql libapache2-mod-php php-xml php-mbstring

root@ubuntu:~# cd /tmp/ && wget https://releases.wikimedia.org/mediawiki/1.35/mediawiki-1.35.0.tar.gz

root@ubuntu:~# tar -xvzf /tmp/mediawiki-*.tar.gz

root@ubuntu:~# sudo mkdir /var/lib/mediawiki

root@ubuntu:~# sudo mv mediawiki-/ /var/www/html/mediawiki

root@ubuntu:~# sudo chown -R 755:www-data /var/www/html/

root@ubuntu:~# sudo mysql -u root -p

The below commands show the setup needed to create a new database name 'SEC440' and a new user name 'mediawikiuser' within mysql:

mysql> CREATE DATABASE SEC440;

mysql> CREATE USER 'mediawikiuser'@localhost' IDENTIFIED BY 'password';

mysql> GRANT ALL ON mediawiki.* TO 'mediawikiuser'@'localhost' IDENTIFIED BY 'password';

mysql> FLUSH PRIVILEGES;

mysql> EXIT;

Now that a database and a user have been made it's time to configure mediawiki using the commands below to navigate to and configure the .conf file:

root@ubuntu:~# vi /etc/apache2/sites-available/mediawiki.conf

Add the lines below to the file and save it, then run the following commands:

ServerAdmin admin@example.com

DocumentRoot /var/www/html/mediawiki/

ServerName localhost

root@ubuntu:~# a2ensite mediawiki.conf

root@ubuntu:~# a2dissite 000-default.conf

root@ubuntu:~# systemctl restart apache2

## Creating the Master and Slave Configuration

Use the following command to go to the configuration file and uncomment the below sections:

root@ubuntu:~# vi /etc/mysql/mysql.conf.d/mysqld.cnf

server-id = 1

log_bin = /var/log/mysql/mysql-bin.log

root@ubuntu:~# systemctl restart mysql

root@ubuntu:~# sudo mysql -u root -p

mysql> CREATE USER 'slave_user'@'localhost' IDENTIFIED BY 'password';

mysql> GRANT REPLICATION SLAVE ON *.* TO 'slave_user'@'localhost';

mysql> SHOW MASTER STATUS\G

The last command should show an output similar to the image below:

![](https://user-images.githubusercontent.com/47860561/111249291-dc97be00-85e1-11eb-8b00-d8c0b6120509.png)

Take note of the File name and the position number, as these are necessary for setting up the slave server.


 