# Remote Code Execution on OpenSSH Version 6.6 and Below

For my final project, I chose to look at a vulnerability that is inherent in all Linux systems running OpenSSL Version 6.6 and below. The vulnerability allows for remote code execution as root, without privilege escalation. It only occurs if the server has been mismanaged to not use ChrootDirectory. Though the vulnerability is listed and has existed for a while there is no exact CVE number for it at this time. While this vulnerability was later patched out, there are still many systems that have the potential to fall victim to this, as not every system has the most up to date version of the program.

## Setting up the Target

I decided to use the old web01 server from previous labs as the target for this project. Since Centos 7 comes with the latest version of OpenSSH, it was necessary to first disable and remove the service from the system before the older more vulnerable version can be installed. Once the service was removed successfully I had to use a curl request as show below, to download the vulnerable version of OpenSSH. 

![](https://user-images.githubusercontent.com/47860561/116911323-b58a5f80-ac14-11eb-96c4-a798af2557a9.png)


## Vulnerability Research Links

https://www.exploit-db.com/exploits/45001

https://labs.secforce.com/2018/03/openssh_exploit_32_and_64_bit/

https://seclists.org/fulldisclosure/2014/Oct/35

https://ftp4.usa.openbsd.org/pub/OpenBSD/OpenSSH/portable/