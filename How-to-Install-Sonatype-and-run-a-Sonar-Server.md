[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" height="260" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/354a0627-c6a3-4db6-be07-63da6218c017">

**In this document we will see a step by step guide on how to install Sonatype and run a sonar server on Ubuntu OS**

**What is SonarQube?**

SonarQube is an open-source platform used for continuous inspection of code quality to perform automatic reviews with static code analysis to detect bugs, code smells, and security vulnerabilities in your codebase. It provides insights into the health and maintainability of your code, helping teams deliver better software.

**Role of SonarQube in CI/CD:**

In a CI/CD pipeline, SonarQube plays several crucial roles:

Code Quality Analysis: 

SonarQube analyzes your codebase and provides detailed reports on code quality metrics, such as code duplication, complexity, and maintainability.

Bugs and Vulnerabilities Detection: 

SonarQube identifies potential bugs, security vulnerabilities, and code smells in your code, allowing developers to address them early in the development process.

Integration with CI/CD Tools: 

SonarQube integrates seamlessly with popular CI/CD tools like Jenkins, GitLab CI/CD, and Azure DevOps, enabling automatic code analysis as part of the build and deployment process.

Continuous Feedback: 

By integrating SonarQube into CI/CD pipelines, teams receive continuous feedback on code quality, allowing them to make informed decisions and prioritize technical debt reduction efforts.

**Installation Steps:**

1. Run a ubuntu instance and login to it.

2. Update the repositories by running 

  ` sudo apt-get update`

3. Install Open JDK 17 using below command.

 `sudo apt-get install openjdk-17-jre`

4. SonarQube needs a database . We will install PostgreSQL .
   
      1. First add GPG key of PostgreSQL repository by running following command

               `wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O - | sudo apt-key add -`

      2. Add the PostgreSQL repository for Ubuntu

               `sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >> /etc/apt/sources.list.d/pgdg.list'`

       3. Now let's update ubuntu repository package index

               `sudo apt-get update`
    

     4. Let's install PostgreSQl 15 by running below command

             `sudo apt install postgresql-15`

     5. Check if Postgresql service is enabled by running below command. It should show enabled

             `sudo systemctl is-enabled postgresql`
     6. Check if Postgresql service status running below command. It should show the status

             `sudo systemctl status postgresql`

<img width="628" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/992fae3e-b63e-495b-98d1-35b934f1f3d7">

    7. Now we need to create database and user for SonarQube. Let's login to to the PostgreSQL shell using below command.
                   
             `sudo -u postgres psql`


   8. Now, run the following PostgreSQL queries to create a new database and user for SnonarQube. In this example, you will create the PostgreSQL database and user 'sonarqube'.

             `CREATE USER sonarqube WITH PASSWORD 'Password';`
             `CREATE DATABASE sonarqube OWNER sonarqube;`
             `GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonarqube;`

   9. Now lets check the database and users
       
          ` \l`
          ` \du`
      
<img width="570" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/78a69830-183e-488e-a55b-d54802721879">

  10. Logout from PostgreSQL shell using below command.
           
        `  \q`
5. Now lets install SonarQube 
     

       1. SonarQube needs dedicated user. Run below command to create a User
             
                      ` sudo useradd -b /opt/sonarqube -s /bin/bash sonarqube `     

     2. The SonarQube required the kernel parameter vm.max_map_count to be greater than '524288' and the fx.file-max to be greater than '131072'. Lets open the /etc/sysctl.conf file in VIM editor and add below properties and save the file.

       `sudo vim /etc/sysctl.conf`

   Properties: 
       vm.max_map_count=524288
       fs.file-max=131072 

    3. Run the sysctl command below to apply new changes on the '/etc/sysctl.conf' file.

        `sudo sysctl --system`

   4.  Create a new config file '/etc/security/limits.d/99-sonarqube.conf' using the following command.

     ` sudo vim /etc/security/limits.d/99-sonarqube.conf`

  and add below configuration to that file

    sonarqube   -   nofile   131072
    sonarqube   -   nproc    8192

    5. Install unzip and wget using below command.

         `sudo apt-get install unzip wget `     

    6. Download SonarQube package using below command

       `sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.6.1.59531.zip`

    7. Unzip Sonarqube zip file

      `sudo unzip sonarqube-9.6.1.59531.zip`

    8. Move the directory 'sonarqube-9.6.1.59531' to the '/opt/sonarqube' using the below command.

     `sudo mv sonarqube-9.6.1.59531 /opt/sonarqube`

   9. Change the ownership of the SonarQube installation directory '/opt/sonarqube' to the user 'sonarqube' via the chown command as below.

      `sudo chown -R sonarqube:sonarqube /opt/sonarqube`

   10. First lets add the Postgre database details into SonarQube properties by editing /opt/sonarqube/conf/sonar.properties

     `sudo vim /opt/sonarqube/conf/sonar.properties`

    and add below details

     sonar.jdbc.username=sonarqube
     sonar.jdbc.password=Password

     sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube
         

     comment below property
       #sonar.search.javaOpts

     Uncomment below properties

      sonar.web.host=127.0.0.1
      sonar.web.port=9000
      sonar.web.javaAdditionalOpts=-server

      sonar.log.level=INFO
      sonar.path.logs=logs


        11.   Now, we will set up the systemd service file for SonarQube by using the systemctl command.

        Run the following command to create a new systemd service file '/etc/systemd/system/sonarqube.service'.

           `sudo vim /etc/systemd/system/sonarqube.service`

       add the below content to the file.

        [Unit]
        Description=SonarQube service
        After=syslog.target network.target

        [Service]
        Type=forking
        ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
        ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
        User=sonarqube
        Group=sonarqube
        Restart=always
        LimitNOFILE=65536
        LimitNPROC=4096

       [Install]
       WantedBy=multi-user.target

      12. Reload the systemd manager by using the following command.
           
           `sudo systemctl daemon-reload`
      

       13. Start the SonarQube service by running below command

          `sudo systemctl start sonarqube.service`

       14. Enable the service
      
          `sudo systemctl enable sonarqube.service`

      15. Check the status of SonarQube by running below command

         `sudo systemctl status sonarqube`

     16. Now we can install nginx as a reverse proxy on this server so that we will accept request on default http port and forward it to 9000.This can be done for security concerns or to consolidate multiple disparate applications.

     17. Install Nginx webserver in Ubuntu using below command.

            sudo apt-get install nginx
 
    18. Verify if nginx service is enabled by running below command

          sudo systemctl is-enabled nginx

    19. Verify the status of nginx using below command

         sudo systemctl status nginx

   

 
