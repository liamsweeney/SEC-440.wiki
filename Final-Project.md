# SEC-440 Final Project

## Project Description
For my SEC-440 Final project I chose to look into installing T-Pot 20.06 Honeypot on an  Ubuntu 20 VM and ELK Stack on another Ubuntu 20 VM to monitor the honeypot. Both honeypots like T-Pot and monitoring systems like ELK Stack were not as deeply covered in this course, due to this I chose to focus on these two working together. Using these two on my network, I will be able to see where possible threats are coming from, both on the network and geographically.  

## Project Requirements
For both Ubuntu 20 system's I downloaded the latest Ubuntu 20 ISO, and then gave both systems a placement together on their own virtual network where they could communicate with each other. Both VMs I gave 4 gigabits of RAM as well as 50 gigabits of storage. I gave both the T-Pot hosting VM the name of SEC-440 TP and the ELK hosting server the name of SEC-440-ELK T-Pot runs better on more ram, but for the sake of keeping the resource cost lower 4 gigs of RAM was what I originally assigned, as it's the minimum required for creating the ISO image. 

## Installing T-Pot
On the SEC440 TP VM:

First before running any other commands, it's important to run the following commands to update the Ubuntu repositories as well as install git to clone the T-Pot repository:

> `user@ubuntu:~$ sudo apt-get update`

> `user@ubuntu:~$ git clone https://github.com/dtag-dev-sec/tpotce`

> `user@ubuntu:~$ cd tpotce`

Now that the directory exists it's time to run the script that builds the ISO image using this command while in the directory:

> `user@ubuntu:/tpotce$ sudo ./makeiso.sh`

After running this command the tpot.iso and tpot.sha256 files will be generated in the home folder of the T-Pot directory. Now that the ISO file exists it is time to mount it. The way that I mounted the file, I had to restart my system, where it asked what I wanted to boot into, to which I selected the device labeled with T-Pot.

Once I booted up the system it had a few question that needed to be answered before the installation could be completed. This part of the installation was where you set the credentials for the T-Pot users. I left the username as the default tsec, and entered my own unique password. Once I had done this the installation continued for around 20 minutes finally concluding with the T-Pot screen shown below:

![](https://user-images.githubusercontent.com/47860561/102277395-3828b180-3ef6-11eb-8c66-c98c160f5ca7.png)

The name assigned by default to the T-Pot honeypot in this instance is friendlypoppy. At this screen the tsec account credentials can be used to log in to the honeypot, though most changes would usually be made via SSH to the system. 

At this stage T-Pot is installed and running and can be accessed by navigating to the IP and port configurations that it lists from the SEC-440-ELK server, using the created credentials to login. The login screen will look like the one below, that shows what a navigation to the ADMIN GUI looks like:

![](https://user-images.githubusercontent.com/47860561/102278508-eed96180-3ef7-11eb-8fb3-ec7c9f753965.png) 

At this stage T-Pot is ready to be connected to the ELK Stack.

## Installing ELK
On the SEC-440-ELK VM:

### Installing Elasticsearch
The first thing that needs to be done to install ELK is to make sure that the signing key for elasticsearch is already on the system before the packages are downloaded, this is done with the command below:

> `user@ubuntu:~$ wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -`

Just like before with the T-Pot server, it's important to start by updating the systems repositories using the same command as previous: 

> `user@ubuntu:~$ sudo apt-get update`

Now that the system updated it's time to install some packages and add the repository definition required for elasticsearch:

> `user@ubuntu:~$ sudo apt-get install apt-transport-https`

> `user@ubuntu:~$ echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list`

With this done it's now time to update yet again and install elasticsearch:

> `user@ubuntu:~$ sudo apt-get update`

> `user@ubuntu:~$ sudo apt-get install elasticsearch`

With elastisearch installed it's time to edit the elasticsearch .yml file:

user@ubuntu:~$ sudo nano /etc/elasticsearch/elasticsearch.yml

Edit the network section to resemble below:

> `network.host "192.168.241.140"`
> `http.port:9200`
> `cluster.initial_master_nodes: ["192.168.241.140"]`

With the file configured the service can now be started:

> `user@ubuntu:~$ sudo service elasticsearch start`

After doing this service should now be started and it should have some data visible by navigating to the host address with the correct port, 192.168.241.140:9200. That page is show in the image below:

![](https://user-images.githubusercontent.com/47860561/102287211-f6086b80-3f07-11eb-9f18-ea7eb0935ae2.png)

### Installing Logstash
Logstash depends on java, so it is necessary to install this dependency before beginning with the Logstash installation, the following commands enusre java is installed:

> `user@ubuntu:~$ sudo apt-get install default-jre`

> `user@ubuntu:~$ java -version `

The second command should return what version of java is installed if it installed correctly. Now Logstash can be installed:

> `user@ubuntu:~$ sudo apt-get install logstash`

Logstash is installed, but it currently doesn't have a data pipeline configured yet, before this is done the rest of the ELK elements will need to be installed.

### Installing Kibana

Kibana shouldn't require any dependencies being setup beforehand, and can be installed with: 

> `user@ubuntu:~$ sudo apt-get install kibana`

Now it's time to configure Kibana by opening the kibana.yml file with the command below, and then changing the files lines to include the lines below:

> `user@ubuntu:~$ sudo nano /etc/kibana/kibana.yml`

>  `server.port: 5601`
>  `elasticsearch.hosts: ["http://192.168.241.140:9200"]`

After the service has been configured run it using the command below:

> `user@ubuntu:~$ sudo service kibana start`

The Kibana main page is now navigable in the web browser by entering http://192.168.241.140:9200 like shown below:

![](https://user-images.githubusercontent.com/47860561/102292986-37067d00-3f14-11eb-938c-fe1725d79ae0.png)

### Installing Beats
The different beats shippers can be used to move data, metricbeat can be used to create indexes from elastisearch which can be used in Kibana. This is done with the simple commands shown below:

> `user@ubuntu:~$ sudo apt-get install metricbeat`

> `user@ubuntu:~$ sudo service metricbeat start`

## Sending Logs to ELK
To send the logs gathered from T-Pot to ELK so that they can be displayed in Kibana, it requires the ssh daemon on the T-Pot server to be enabled, this is so that there can be an exchange of keeps between the system. The only documentation that guided this process was out of date and did not work. If it were to have worked, the command that would have been used after enabling SSH would have been:

> `user@ubuntu:~$ ssh -p 64295 -l tsec -N -L8080:127.0.0.1:64296 192.168.241.139`

I would have then been able to access my T-Pots logs through the Kibana dashboard by navigating to http://127.0.0.1:8080, where it was set to forward to.

## Lessons Learned/Issues Encountered
As the last few configuration commands show, I was unable to get my connection between ELK Stack and T-Pot to work, despite setting up and installing the ISO to use the ELK compatible version. The main reason that I ran into issues, was that when I first researched for this project I found a decent amount of documentation written that made mention of this version of T-Pot and that it would work with ELK Stack on Ubuntu 20, but when looking more closely through all the documentation, only one of the much older versions from 2015 has directions on how to setup the log stream correctly, which now seem to be outdated. I was unable to use the commands provided in the documentation to open up SSH and port forward for the logs, because they simply didn't work anymore with the current version. This has definitely taught me to read my resources over completely with the goal of finding the key information to verify that all my configurations will work.

Another issue that I encountered had to do with T-Pot's built-in WEB event viewer, that would have visualized it's logs much like the Kibana dashboard would have done. While doing the setup, I had setup the credentials for the tsec user, but the WEB user credentials were never prompted. When I attempted to connect to the server through the web browser, I was unable to login, as it didn't take the credentials I had set, and after a few attempts it became inaccessible, and would no longer prompt for login, simply leading to a redirect on the webpage. This means I have no way of easily seeing what is occurring with my honeypot, since I have no way of visualizing and sorting through the data. I was able to setup and configure both servers aside from the very last configuration, which led to the service being all but useless in the end. This taught me to pay the utmost attention to configuration details, as it's possible that during the installation, I did something to either set or skip setting the credrntials needed for the WEB login.      

## Completion
[Final Project Video Demo](https://champlain.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=6d3d5c2f-ce02-4ccc-aa9f-ac930027d130)

## References
https://towardsdatascience.com/analysing-honeypot-data-using-kibana-and-elasticsearch-5e3d61eb2098

https://stephen-chapendama.medium.com/deploying-monitoring-honeypots-on-gcp-with-kibana-899fef6fdf76

http://github.security.telekom.com/2020/08/honeypot-tpot-20.06-released.html#createiso

https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elastic-stack-on-ubuntu-20-04

https://github.security.telekom.com/2015/03/honeypot-tpot-concept.html#ssh

