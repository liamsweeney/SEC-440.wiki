# Remote Code Execution on OpenSSH Version 6.6 and Below

For my final project, I chose to look at a vulnerability that is inherent in all Linux systems running OpenSSL Version 6.6 and below. The vulnerability allows for remote code execution as root, without privilege escalation. It only occurs if the server has been mismanaged to not use ChrootDirectory. Though the vulnerability is listed and has existed for a while there is no exact CVE number for it at this time. While this vulnerability was later patched out, there are still many systems that have the potential to fall victim to this, as not every system has the most up-to-date version of the program.

## Setting up the Target

I decided to use the old web01 server from previous labs as the target for this project. Since Centos 7 comes with the latest version of OpenSSH, it was necessary to first disable and remove the service from the system before the older more vulnerable version can be installed. Unfortunately, there isn't an option to directly download an older version of OpenSSH via the yum repo, but thankfully each iteration of the program is archived and available to be installed from a separate website. Using a curl request as shown below, the vulnerable version of OpenSSH 6.6p1 can be downloaded:

![](https://user-images.githubusercontent.com/47860561/116911323-b58a5f80-ac14-11eb-96c4-a798af2557a9.png)

It's important to first install some of the dependencies that OpenSSH will need to run such as zlib and OpenSSL. These will be installed in the **/var/lib/sshd** directory, which may need to be created if previous SSH services haven't been on the system. They can be installed with the following set of commands after the required versions are downloaded in tar.gz format: 

[Root@Web-01-Liam ~]$ tar -xzvf zlib-1.1.4.tar.gz

[Root@Web-01-Liam ~]$ tar -xzvf openssl-1.1.1a.tar.gz

[Root@Web-01-Liam ~]$ tar -xzvf openssh-3.5p1.tar.gz

After decompressing these files, it's time to build them before moving on to installing OpenSSL. To do that the follwoing commands are necessary. 

[Root@Web-01-Liam ~]$ cd zlib-1.1.4 

[Root@Web-01-Liam ~]$ ./configure

[Root@Web-01-Liam ~]$ make

[Root@Web-01-Liam ~]$ make install

Take note that when setting up OpenSSL the command used is different from above "./config" instead of "./configure"

[Root@Web-01-Liam ~]$ cd ../openssl-1.1.1

[Root@Web-01-Liam ~]$ ./config

[Root@Web-01-Liam ~]$ make

[Root@Web-01-Liam ~]$ make test

(If this outputs without issue the next command can be put in)

[Root@Web-01-Liam ~]$ make install


Now that the service has been downloaded and its dependencies have been installed, it is time to set up OpenSSH. Since I had previously disabled and removed the service, it was necessary to recreate the previous **/var/lib/sshd** directory to host my OpenSSH service and its dependencies. Due to this specific vulnerability relating to Chroot, I did not specify any ownership of the directory, instead just creating a user for the directory, to simulate the environment in which this vulnerability can take place. While inside the directory the command "./configure" is used to compile the program and finalize the installation. If the installation works without any errors the output should look something like the image below:

![](https://user-images.githubusercontent.com/47860561/116915385-f0db5d00-ac19-11eb-94f0-2c2882762461.png)  

I had to stop a few times during the installation process to install dependencies that had not been previously installed for the "./configure" command to function properly, such as "gcc" since the system had no compiler installed. Unfortunately in my installation of OpenSSH 6.6p1, the installation failed to work correctly, and the files would not associate with sshd.service.

## Script for Exploitation

Secforce, one of the organizations responsible for documenting this vulnerability, provides a walkthrough to how to produce a script for exploitation. The bulk of the script can be seen below:

![](https://user-images.githubusercontent.com/47860561/116953194-a75f3200-ac5a-11eb-9cf1-48b60b03d68c.png)

![](https://user-images.githubusercontent.com/47860561/116953345-fc02ad00-ac5a-11eb-8190-cee52edb15bf.png)

![](https://user-images.githubusercontent.com/47860561/116953378-1d639900-ac5b-11eb-8aee-ee3ec50c4b91.png)

![](https://user-images.githubusercontent.com/47860561/116953444-42580c00-ac5b-11eb-9d5c-ed3e7ae902e2.png)

## Final Reflection

I ran into quite a few issues, with OpenSSL and getting the older version to work and be recognized as the sshd service. When originally researching vulnerabilities to investigate and use for the project, I chose OpenSSL as most of the other vulnerabilities had to do with paid for organizational programs that I did not have the ability to freely access. This made it feel more limited in the scope of what I could work with when I first began researching. I had also never had to install any form of SSH service by hand, and not from a repo, which added to the difficulty.

## Vulnerability Research Links

https://www.exploit-db.com/exploits/45001

https://labs.secforce.com/2018/03/openssh_exploit_32_and_64_bit/

https://seclists.org/fulldisclosure/2014/Oct/35

https://ftp4.usa.openbsd.org/pub/OpenBSD/OpenSSH/portable/