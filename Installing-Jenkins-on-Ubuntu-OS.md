[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" height="260" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/354a0627-c6a3-4db6-be07-63da6218c017">

**In this document we will see a step by step guide on how to install Jenkins on Ubuntu OS**

1. Launch your ubuntu instance and login to it

2. Update the repositories by running below command

 ` sudo apt update`
3. Install Java by running below command

     sudo apt install fontconfig openjdk-17-jre

4. Add the required keys by running below command

  `sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \`
  `https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key`

5. Add the repository

   `echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \`
  `https://pkg.jenkins.io/debian-stable binary/ | sudo tee \`
  `/etc/apt/sources.list.d/jenkins.list > /dev/null`

6. Now update the repository

   `sudo apt-get update`

7. Now install Jenkins and if prompted press Y

   `sudo apt-get install jenkins`

8. If you are running Jenkins in an EC2 instance make sure to allow inbound traffic on port 8080 in your instance's security group.

9. Now open your browser and type
   http:<host-ip>:8080

10. Now you should see your Jenkins instance up and running 

<img width="779" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/9d8e7fed-7a48-48b8-93ae-680de9ff7e68">


  