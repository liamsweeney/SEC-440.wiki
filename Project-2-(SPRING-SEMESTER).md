#  PROJECT 2
This project was aimed at making the network redundant, it was accomplished through the use of proxies and load balancers. Below are the changes necessary to the systems in order for this to work.
## On the VyOS Systems
vyos@vyos01/02-yourname:~$  configure

vyos@vyos01/02-yourname:~#  set nat source rule 15 description 'NAT FROM LAN to WAN'

vyos@vyos01/02-yourname:~#  set nat source rule 15 outbound-interface 'eth0'

vyos@vyos01/02-yourname:~#  set nat source rule 15 source address 10.0.5.0/24

vyos@vyos01/02-yourname:~#  set nat source rule 15 translation address 'masquerade'

vyos@vyos01/02-yourname:~#  set nat source rule 20 outbound-interface 'eth2'

vyos@vyos01/02-yourname:~#  set nat source rule 20 source address '10.0.5.0/24'

vyos@vyos01/02-yourname:~#  set nat source rule 20 translation address 'masquerade' 

vyos@vyos01/02-yourname:~# set nat source rule 10 outbound-interface 'eth0'

vyos@vyos01/02-yourname:~# set nat source rule 10 source address '10.0.6.0/24'

vyos@vyos01/02-yourname:~#  set nat source rule 10 translation address 'masquerade'

vyos@vyos01/02-yourname:~# set nat destination rule 20 description 'OPT-HTTP'

vyos@vyos01/02-yourname:~# set nat destination rule 20 destination port 80

vyos@vyos01/02-yourname:~# set nat destination rule 20 inbound-interface 'eth0'

vyos@vyos01/02-yourname:~# set nat destination rule 20 protocol 'tcp'

vyos@vyos01/02-yourname:~# set nat destination rule 20 translation address '10.0.6.10'

vyos@vyos01/02-yourname:~# commit

vyos@vyos01/02-yourname:~# save

### Now that the rules are set, both VyOS boxes should look something like this:
![](https://user-images.githubusercontent.com/47860561/107993455-76028e80-6fa8-11eb-9e41-2e58c1aa6033.png)

![](https://user-images.githubusercontent.com/47860561/107993536-a6e2c380-6fa8-11eb-8de9-3c8dc08587cc.png)

![](https://user-images.githubusercontent.com/47860561/107993667-fa551180-6fa8-11eb-8275-fa544a072c80.png)
 
## On WEB-01 and WEB-02:
Using nmuti make sure that both systems are networked correctly with the gateway and DNS servers set to the same '10.0.5.1' address. On the command line for both systems you'll want to enter the below command. If WEB-02 has yet to be setup at all, adding a firewall rule for port 22/tcp maybe necessary as well:

[root@WEB-01/2-yourname ~]# sudo firewall-cmd --permanent --add-port=80/tcp

[root@WEB-01/2-yourname ~]#firewall-cmd --reload 

The below image shows what the firewall on both devices should look like after the port is added:
![](https://user-images.githubusercontent.com/47860561/107994752-39846200-6fab-11eb-9371-0aa9e205824b.png)

## On the HA1 and HA2 Systems
Configure the IP addresses by editing the file as shown below:
![](https://user-images.githubusercontent.com/47860561/108011638-7f562000-6fd5-11eb-9d07-29b1ad028a69.png)

After a quick restart you should now update the systems and download the proxy applications using the below commands:

champuser@ubuntu:~$ sudo -i

root@ubuntu:~$ apt-get update

root@ubuntu:~$ apt-get install haproxy

root@ubuntu:~$ apt-get install keepalived

Then using your editing tool of choice go into the /etc/haproxy/haproxy.cfg file and add the following lines to the bottom of the file:
![](https://user-images.githubusercontent.com/47860561/96931311-16c5bf00-148b-11eb-9550-a89d2094709f.PNG)

After this has been done go into the /etc/keepalived/keepalived.conf file and add the following using your text editor of choice:
![](https://user-images.githubusercontent.com/47860561/108015854-2a1f0c00-6fdf-11eb-916a-4d00929fa622.png)

Now that both systems have been configured its time to restart both service to complete the project. This is done using the following commands:

champuser@ubuntu:~$ systemctl restart haproxy

champuser@ubuntu:~$ systemctl restart keepalived 

## Reflection

Despite having done this project once before, I still experienced issues with the Ubuntu servers and getting them set up using netplan, as well as making it so haproxy and keeplaived work properly. What I was able to do and make work correctly on one proxy system failed on another without giving me a chance to make it work. I was unable to complete the project fully at the moment due to the failure of the second proxy server for which I couldn't find a solution. The issue seemed to stem from me disabling then re-enabling the service to try and fix it, which caused it to endlessly restart and fail due too many restarts. 
