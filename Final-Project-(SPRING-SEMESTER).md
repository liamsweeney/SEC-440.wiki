# Remote Code Execution on OpenSSH Version 6.6 and Below

For my final project, I chose to look at a vulnerability that is inherent in all Linux systems running OpenSSL Version 6.6 and below. The vulnerability allows for remote code execution as root, without privilege escalation. It only occurs if the server has been mismanaged to not use ChrootDirectory. Though the vulnerability is listed and has existed for a while there is no exact CVE number for it at this time. While this vulnerability was later patched out, there are still many systems that have the potential to fall victim to this, as not every system has the most up to date version of the program.

## Setting up the Target

I decided to use the old web01 server from previous labs as the target for this project. Since Centos 7 comes with the latest version of OpenSSH, it was necessary to first disable and remove the service from the system before the older more vulnerable version can be installed. Unfortunately there isn't an option to directly download an older version of OpenSSH via the yum repo, but thankfully each iteration of the program is archived and available to be installed from a separate website. Using a curl request as show below, the vulnerable version of OpenSSH 6.6p1 can be downloaded:

![](https://user-images.githubusercontent.com/47860561/116911323-b58a5f80-ac14-11eb-96c4-a798af2557a9.png)


Now that the service has been downloaded it's time to install it. Since I had previously disabled and removed the service, it was necessary to recreate the previous **/var/lib/sshd** directory to host my OpenSSH service. Due to this specific vulnerability relating to Chroot, I did not specify any ownership of the directory, instead just creating a user for the directory, to simulate the environment in which this vulnerability can take place. Using a quick move command, I moved the unencrypted "openssh-6.6p1" directory to it's new home. While inside the directory the command "./configure" is used to compile the program and finalize the installation. If the installation works without any errors the output should look something like the image below:

![](https://user-images.githubusercontent.com/47860561/116915385-f0db5d00-ac19-11eb-94f0-2c2882762461.png)  

I had to stop a few times during the installation process to install dependencies that had not been previously installed for the "./configure" command to function properly.  


## Vulnerability Research Links

https://www.exploit-db.com/exploits/45001

https://labs.secforce.com/2018/03/openssh_exploit_32_and_64_bit/

https://seclists.org/fulldisclosure/2014/Oct/35

https://ftp4.usa.openbsd.org/pub/OpenBSD/OpenSSH/portable/