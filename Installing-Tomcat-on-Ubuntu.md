Let's see the step by step by step guide on how to install tomcat on ubuntu.

1. Launch your ubuntu instance and login to it

2. Install java in it. Follow the  link on [How to Install Java on Ubuntu OS](https://github.com/kloudblogs/How-To-Install/wiki/How-to-Install-and-Uninstall-Java-on-Ubuntu).

3. Move to /opt directory by running below command

   `cd /opt`

4. Get the the tar link of the tomcat version you want to download from [Tomcat Download Site](https://tomcat.apache.org/download-10.cgi)

5. In this demonstration we are going to download tomcat 10. Below is the link to download tomcat 10.

    https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.23/bin/apache-tomcat-10.1.23.tar.gz

<img width="534" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/71b24e62-54d2-4dcc-8590-e74bb3f8d68e">


6. Now use wget to download tomcat
   
   `sudo wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.23/bin/apache-tomcat-10.1.23.tar.gz`

7. Switch to root user using below command
 
   `sudo su`

8. Untar the downloaded package by running below command

    `tar -xzvf apache-tomcat-10.1.23.tar.gz` 

9. Now rename the tomcat package to a short name by running below command

    `mv apache-tomcat-10.1.23 tomcat10`

10. Go inside bin directory by running below command
   

      `cd tomcat10/bin `
      and run 
      `sh startup.sh`

11. If you are running an EC2 instance for this tomcat server make sure to allow 8080 custom TCP port in security group inbound rule. Tomcat's default port is 8080.

12. Now type http://<host-ip>:8080 in your browser and you can see your tomcat running.

 
  
<img width="782" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/ef7045da-c36d-40ca-852b-b30e87393100">



