# **PROJECT 1**
First set all network adapters on all the devices to the correct networks. Then go on to both Vyos systems, log on, and enter the following in each:

## **ON VYOS 1 & 2**

vyos@vyos01/02-yourname:~$ configure

vyos@vyos01/02-yourname:~# set system host-name vyos01/02-yourname

vyos@vyos01/02-yourname:~# commit

vyos@vyos01/02-yourname:~# save

vyos@vyos01/02-yourname:~# exit

vyos@vyos01/02-yourname:~$ reboot

**The next commands will set the network interfaces.**

vyos@vyos01/02-yourname:~# set interfaces ethernet eth0 address 10.0.17.20/24

vyos@vyos01/02-yourname:~# set interfaces ethernet eth0 description SEC440-WAN

vyos@vyos01/02-yourname:~# set interfaces ethernet eth1 description SEC440-LAN

vyos@vyos01/02-yourname:~# set interfaces ethernet eth1 address 10.0.5.2/24

vyos@vyos01/02-yourname:~# set interfaces ethernet eth2 description SEC440-OPT

vyos@vyos01/02-yourname:~# set interfaces ethernet eth2 address 10.0.6.2/24

vyos@vyos01/02-yourname:~# commit

vyos@vyos01/02-yourname:~# save

**The below set of commands will be the firewalls ruleset for now.**

vyos@vyos01/02-yourname:~# set nat destination rule 10 description HTTP

vyos@vyos01/02-yourname:~# set nat destination rule 10 destination port 80

vyos@vyos01/02-yourname:~# set nat destination rule 10 inbound-interface eth0

vyos@vyos01/02-yourname:~# set nat destination rule 10 protocol tcp

vyos@vyos01/02-yourname:~# set nat destination rule 10 translation address 10.0.5.100

vyos@vyos01/02-yourname:~# set nat destination rule 15 destination port 22

vyos@vyos01/02-yourname:~# set nat destination rule 15 inbound-interface eth0

vyos@vyos01/02-yourname:~# set nat destination rule 15 protocol tcp

vyos@vyos01/02-yourname:~# set nat destination rule 15 translation address 10.0.5.100

vyos@vyos01/02-yourname:~# set nat source rule 10 description NAT FROM LAN to WAN

vyos@vyos01/02-yourname:~# set nat source rule 10 outbound-interface eth0

vyos@vyos01/02-yourname:~# set nat source rule 10 source address 10.0.5.0/24

vyos@vyos01/02-yourname:~# set nat source rule 10 translation address masquerade

vyos@vyos01/02-yourname:~# set protcols static route 0.0.0.0/0 next-hop 10.0.17.2

vyos@vyos01/02-yourname:~# commit

vyos@vyos01/02-yourname:~# save

**The next set of commands handles the DNS for the systems**

vyos@vyos01/02-yourname:~# set service dns forwarding allow-from 10.0.5.0/24

vyos@vyos01/02-yourname:~# set service dns forwarding allow-from 10.0.6.0/24

vyos@vyos01/02-yourname:~# set service dns forwarding listen-address 10.0.5.2

vyos@vyos01/02-yourname:~# set service dns forwarding listen-address 10.0.6.2

vyos@vyos01/02-yourname:~# set service dns forwarding system

vyos@vyos01/02-yourname:~# commit

vyos@vyos01/02-yourname:~# save

## ****ON WEB-01****

[root@web01-yourname ~]# nmtui

![](https://user-images.githubusercontent.com/47860561/93721306-1ae58080-fb5d-11ea-8a68-f87b80409a3a.png)

The above image shows the configuration changes necessary for it to be networked correctly. The commands below allow for http and ssh to come through WEB-01's firewall permanently. 

[root@web01-yourname ~]#sudo firewall-cmd --zone=public --permanent --add-port=80/tcp

[root@web01-yourname ~]#sudo firewall-cmd --zone=public --permanent --add-port=22/tcp

[root@web01-yourname ~]#yum install -y httpd

[root@web01-yourname ~]#yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm

[root@web01-yourname ~]#systemctl restart sshd

[root@web01-yourname ~]#systemctl restart httpd

## **ON XBUNTU-WAN**

The below image shows how to reach the network settings using the highlighted file paths.

 ![](https://user-images.githubusercontent.com/47860561/93721541-01453880-fb5f-11ea-997c-5ce1450e999d.JPG)

## **ON XBUNTU-LAN**

The below image shows how to reach the network settings using the highlighted file paths.

![](https://user-images.githubusercontent.com/47860561/93721744-fc34b900-fb5f-11ea-8a92-31c663242d14.JPG)

## PROJECT 1 REFLECTIONS

I ran into quite few issues, and in the end my WAN networking was still not fully functional, despite my firewall rules and network setup seemingly being correct. Despite this I was able to make the rest of the Project 1 network work. I was able to learn how to setup VRRP for redundancy on for servers in case of one firewall going down. For most of the project the commands entered were a refresher on how to work in the vyos, centos, and ubuntu environments with the basic setup of the network. The issues that arose during setup were mostly due to my original misunderstandings about how VRRP worked, and some confusion over what IP should have been set for the DNS in the firewall and on the ubuntu systems.  

 





   