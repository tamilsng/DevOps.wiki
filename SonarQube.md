**GCP Redhat 7 Ram 3.75 or Amazon linux 1 (AMI ID - amzn2-ami-hvm-2.0.20191116.0-x86_64-gp2 (ami-0ce933e2ae91880d3))**

**sonarqube 6**

***
**Reference**
https://github.com/ValaxyTech/DevOpsDemos/blob/master/SonarQube/SonarQube_Installation.MD
https://www.youtube.com/watch?v=zRQrcAi9UdU

new version 6.7
https://www.youtube.com/watch?v=wxYRZ3K7Jr0

yum install mysql wget unzip java-1.8.0-openjdk -y

cd /opt

wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-6.0.zip

unzip sonarqube-6.0.zip

mv /opt/sonarqube-6.0 /opt/sonar

vi /opt/sonar/conf/sonar.properties

cd sonarqube/bin/linux-x86-64

./sonar.sh start

---------------------------------------------------------------------------------------------------

**Edit sonar properties file to uncomment and provide required information for below properties.**

File Name: /opt/sonar/conf/sonar.properties

sonar.jdbc.username=sonar

sonar.jdbc.password=sonar

sonar.jdbc.url=jdbc:mysql://<RDS_DATABAE_ENDPOINT>:3306/sonaruseUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance&useSSL=false

sonar.web.host=0.0.0.0

sonar.web.context=/sonar

---------------------------------------------------------------------------------------------------

**You can run SQ without a DB connection but Embedded database should be used for evaluation purpose only**

**The embedded database will not scale, it will not support upgrading to newer versions of SonarQube, and there is no support for migrating your data out of it into a different database engine.**

**If you want to use db separatly use db installed on server or use RDS .**
---------------------------------------------------------------------------------------------------

**Allow RDS instance security group to access SonarQube server**

**Connect to RDS instance with database credentials**

mysql -h <RDS_Instance_endpoint>:3306 -u <DB_USER_NAME> -p <DB_PASSWORD> 

mysql -h mydb.cvvt2qjlewlw.ap-south-1.rds.amazonaws.com -P 3306 -u sq -p

**Create a new sonar database**

CREATE DATABASE sonar CHARACTER SET utf8 COLLATE utf8_general_ci;

**Create a local and a remote user**

CREATE USER sonar@localhost IDENTIFIED BY 'sonar';
CREATE USER sonar@'%' IDENTIFIED BY 'sonar';

**Grant database access permissions to users**

GRANT ALL ON sonar.* TO sonar@localhost;
GRANT ALL ON sonar.* TO sonar@'%';

**check users and databases**

use mysql
show databases;
SELECT User FROM mysql.user;
FLUSH PRIVILEGES;
QUIT

------------------------------------------------------------------------------------------------------

**Sonar Scanner Installation**

Installed on jenkins Machine

https://github.com/ValaxyTech/DevOpsDemos/blob/master/SonarQube/Sonar_Integration_with_Jenkins.MD
https://www.youtube.com/watch?v=k-3krTRuAFA

**Steps :**

cd /opt/

wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-3.2.0.1227-linux.zip

unzip sonar-scanner-cli-3.2.0.1227-linux.zip 

mv sonar-scanner-3.2.0.1227-linux /opt/sonar_scanner

vi /opt/sonar_scanner/conf/sonar-scanner.properties

#----- Default SonarQube server
sonar.host.url=http://34.70.171.104:9000