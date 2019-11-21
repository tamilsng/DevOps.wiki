**Reference**

https://github.com/ValaxyTech/DevOpsDemos/blob/master/Nexus/Nexus_Installation.MD

https://www.coachdevops.com/2019/10/how-to-setup-sonatype-nexus-3-on-redhat.html

https://github.com/carreerit/mavenrepo

-------------------------------------------------------
Use Amazon Linux 

------------------------------------------------

Installation Script

1. #!/bin/bash
1. yum install java-1.8.0-openjdk -y
1. cd /opt
1. wget https://sonatype-download.global.ssl.fastly.net/nexus/3/nexus-3.0.2-02-unix.tar.gz
1. tar -zxvf  nexus-3.0.2-02-unix.tar.gz
1. mv /opt/nexus-3.0.2-02 /opt/nexus
1. sudo adduser nexus
1. echo 'nexus   ALL=(ALL)       NOPASSWD: ALL' >> /etc/sudoers
1. chown -R nexus:nexus /opt/nexus
1. echo 'run_as_user="nexus"' > /opt/nexus/bin/nexus.rc
1. ln -s /opt/nexus/bin/nexus /etc/init.d/nexus
1. su - nexus
1. service nexus start


------------------------------------------------------------------

Login nexus server from browser on port 8081

http://<Nexus_server>:8081

Use default credentials to login

username : admin
password : admin123


