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

       7. Now we need to create database and user for SonarQube. Let's login to to the PostgreSQL shell using below command
                   
             `sudo -u postgres psql`


       8. Now, run the following PostgreSQL queries to create a new database and user for SnonarQube. In this example, you will create the PostgreSQL database and user 'sonarqube'.

             `CREATE USER sonarqube WITH PASSWORD 'Password';`
             `CREATE DATABASE sonarqube OWNER sonarqube;`
             `GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonarqube;`

       9. Now lets check the database and users
       
          ` \l`
          ` \du`
      
<img width="570" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/78a69830-183e-488e-a55b-d54802721879">

      10. Logout from PostgreSQL shell using below command
           
        `  \q`
                 



 
