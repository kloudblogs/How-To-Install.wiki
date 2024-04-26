[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" height="260" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/354a0627-c6a3-4db6-be07-63da6218c017">

**In this document we will see a step by step guide on how to install Jenkins on Ubuntu OS**

1. Launch your ubuntu instance and login to it

2. Install java in it. Follow the  link on [How to Install Java on Ubuntu OS](https://github.com/kloudblogs/How-To-Install/wiki/How-to-Install-and-Uninstall-Java-on-Ubuntu).

3. Add the required keys by running below command

  `sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \`
  `https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key`

4. Add the repository

   `echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]" \`
  `https://pkg.jenkins.io/debian-stable binary/ | sudo tee \`
  `/etc/apt/sources.list.d/jenkins.list > /dev/null`

5. Now update the repository

   `sudo apt-get update`

6. Now install Jenkins and if prompted press Y

   `sudo apt-get install jenkins`

  