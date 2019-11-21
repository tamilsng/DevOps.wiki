**Reference**

https://github.com/ValaxyTech/DevOpsDemos/blob/master/Nexus/Nexus_Installation.MD

https://www.coachdevops.com/2019/10/how-to-setup-sonatype-nexus-3-on-redhat.html

https://github.com/carreerit/mavenrepo

-------------------------------------------------------
Use Amazon Linux 

------------------------------------------------

Installation Script

* #!/bin/bash
* yum install java-1.8.0-openjdk -y
* cd /opt
* wget https://sonatype-download.global.ssl.fastly.net/nexus/3/nexus-3.0.2-02-unix.tar.gz
* tar -zxvf  nexus-3.0.2-02-unix.tar.gz
* mv /opt/nexus-3.0.2-02 /opt/nexus
* sudo adduser nexus
* echo 'nexus   ALL=(ALL)       NOPASSWD: ALL' >> /etc/sudoers
* chown -R nexus:nexus /opt/nexus
* echo 'run_as_user="nexus"' > /opt/nexus/bin/nexus.rc
* ln -s /opt/nexus/bin/nexus /etc/init.d/nexus
* su - nexus
* service nexus start




------------------------------------------------------------------

Login nexus server from browser on port 8081

http://<Nexus_server>:8081

Use default credentials to login

username : admin
password : admin123


