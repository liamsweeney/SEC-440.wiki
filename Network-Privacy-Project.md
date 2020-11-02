# Privacy Technology Research and Prototype Proposal

Pritunl is an open source VPN server software that was developed on the OpenVPN platform. This software is available for most distributions of Linux due to it being based off of OpenVPN.  
* General References
  * https://blog.anilozturk.co/setup-a-vpn-server-with-pritunl-on-ubuntu-18-04/
  * https://www.howtoforge.com/how-to-setup-a-vpn-server-using-pritunl-on-ubuntu-1804/
  * https://github.com/pritunl/pritunl

# Overview
For this project Isaac Reeves and I plan to research how to install and configure Pritunl on both the server and client ends. The documentation below will show how to install and configure the Pritunl service. 

# Objectives
* Create AWS Ubuntu 18.04 Environment
* Make sure Ubuntu-lan is configured in VM environment
* Install Pritunl service and configure users and settings
* Open security port 10965 UDP as ephemeral port for VPN

# Build Procedures
## Installing Pritunl
With an Ubuntu 18.04 server setup using AWS use the following commands to install Pritunl on the system:

ubuntu@ec2-[YOUR IP]:~$ sudo systemctl stop apache2

ubuntu@ec2-[YOUR IP]:~$ sudo tee /etc/apt/sources.list.d/pritunl.list << EOF
deb http://repo.pritunl.com/stable/apt bionic main
EOF

ubuntu@ec2-[YOUR IP]:~$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com --recv 7568D9BB55FF9E5287D586017AE645C0CF8E292A

ubuntu@ec2-[YOUR IP]:~$ sudo apt update

ubuntu@ec2-[YOUR IP]:~$ sudo apt-get --assume-yes install pritunl mongodb-server

ubuntu@ec2-[YOUR IP]:~$ sudo systemctl start pritunl mongodb ; sudo systemctl enable pritunl mongodb

Now we need to get the setup key from the server by navigating to the servers IP address in a web browser, this can be seen in the image below:

![SEC-440 Federated Id 1](https://user-images.githubusercontent.com/47860561/97823527-447ae700-1c87-11eb-8384-1264e1ca2d6b.PNG)

After this done the key needs to be received by entering the following command

ubuntu@ec2-[YOUR IP]:~$ sudo pritunl setup-key

## Configuring Pritunl
Now that the server has been installed, it is time to configure it. This is accomplished by navigating to the address of the server in a webrowser to access the web login. The image below shows what that login screen should look like:

![image](https://user-images.githubusercontent.com/47860561/97822853-27ddaf80-1c85-11eb-9686-5d4885238f5c.png)

Once logged on all the configuration should resemble the images below for the users and servers 

![SEC-440 Security ID 1](https://user-images.githubusercontent.com/47860561/97827043-21553500-1c91-11eb-9e64-38cf8d9c9fbe.PNG)


![SEC-440 Security ID 2](https://user-images.githubusercontent.com/47860561/97827076-4053c700-1c91-11eb-8e1c-09fd3f173963.PNG)

![SEC-440 Security ID 3](https://user-images.githubusercontent.com/47860561/97827115-595c7800-1c91-11eb-9fbe-89f56a5acc61.PNG)

![SEC-440 Security ID 4](https://user-images.githubusercontent.com/47860561/97827152-742eec80-1c91-11eb-90ff-8f100b1b8b72.PNG)

## Testing
This link leads to a video that tests the system by starting it, accessing it, and using it: https://drive.google.com/file/d/1PB291AeA3OMVD_l0mEIpAGntiobKhkvn/view






