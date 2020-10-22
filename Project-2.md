#  PROJECT 2
This project was aimed at making the network redundant, it was accomplished through the use of proxies and load balancers. Below are the changes necessary to the systems in order for this to work.
## On the VyOS Systems
vyos@vyos01/02-yourname:~$  configure

vyos@vyos01/02-yourname:~#  set nat source rule 10 description 'NAT FROM LAN to WAN'

vyos@vyos01/02-yourname:~#  set nat source rule 10 outbound-interface 'eth0'

vyos@vyos01/02-yourname:~#  set nat source rule 10 source address 10.0.5.0/24

vyos@vyos01/02-yourname:~#  set nat source rule 10 translation address 'masquerade'

vyos@vyos01/02-yourname:~#  set nat source rule 11 outbound-interface 'eth2'

vyos@vyos01/02-yourname:~#  set nat source rule 11 source address '10.0.5.0/24'

vyos@vyos01/02-yourname:~#  set nat source rule 11 translation address 'masquerade' 

vyos@vyos01/02-yourname:~# set nat source rule 12 outbound-interface 'eth0'

vyos@vyos01/02-yourname:~# set nat source rule 12 source address '10.0.6.0/24'

vyos@vyos01/02-yourname:~#  set nat source rule 12 translation address 'masquerade'

vyos@vyos01/02-yourname:~# set nat destination rule 10 description 'HTTP'

vyos@vyos01/02-yourname:~# set nat destination rule 10 destination port 80

vyos@vyos01/02-yourname:~# set nat destination rule 10 inbound-interface 'eth0'

vyos@vyos01/02-yourname:~# set nat destination rule 10 protocol 'tcp'

vyos@vyos01/02-yourname:~# set nat destination rule 10 translation address '10.0.6.10'

vyos@vyos01/02-yourname:~# commit

vyos@vyos01/02-yourname:~# save

### Now that the rules are set, both VyOS boxes should look something like this:
![](https://user-images.githubusercontent.com/47860561/96905176-1c5cde00-1466-11eb-89c5-6e90c7a69a5a.PNG)
 
## On Web01 and Web02:
Using nmuti make sure that both devices are networked correctly with the gateway and DNS servers set to the same '10.0.5.1' address. On the command line for both devices youll want to enter the below command:

[root@web01/2-yourname ~]# sudo firewall-cmd --permanent --add-port=80/tcp

[root@web01/2-yourname ~]#firewall-cmd --reload 

The below image shows what the firewall on both devices should look like after the port is added:
![](https://user-images.githubusercontent.com/47860561/96909276-d3a82380-146b-11eb-9ede-db7a025ece37.PNG)


