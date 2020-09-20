# **PROJECT 1**
First set all network adapters on all the devices to the correct networks. Then go on to both Vyos systems, log on, and enter the following in each:

**ON VYOS 1 & 2**

vyos@vyos01/02-yourname:~$ configure

vyos@vyos01/02-yourname:~# set system host-name vyos01/02-yourname

vyos@vyos01/02-yourname:~# commit

vyos@vyos01/02-yourname:~# save

vyos@vyos01/02-yourname:~# exit

vyos@vyos01/02-yourname:~$ reboot

****ON WEB-01****

[root@web01-yourname ~]# nmtui

![](https://user-images.githubusercontent.com/47860561/93721306-1ae58080-fb5d-11ea-8a68-f87b80409a3a.png)

The above image shows the configuration changes necessary for it to be networked correctly. 







   