[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" height="260" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/354a0627-c6a3-4db6-be07-63da6218c017">

**In this document we will see a step by step guide on how to install Nexus on Cent OS**

1. Launch your centos instance and login to it.
2. Install openjdk 8 using below command

     `sudo yum install java-1.8.0-openjdk.x86_64 wget -y`  

3. Download nexus tar file using below command
   
    sudo wget [https://download.sonatype.com/nexus/3/latest-unix.tar.gz](https://download.sonatype.com/nexus/3/latest-unix.tar.gz?trk=article-ssr-frontend-pulse_little-text-block)

4. Untar the downloaded file using below command

    tar -xvzf latest-unix.tar.gz

6. Make a directory nexus in side /opt

    sudo cd /opt
    sudo mkdir nexus

7. Copy the un tared folders to /opt/nexus
 
   sudo sp -r * /opt/nexus

8. Create a user called nexus
  
   sudo adduser nexus

9. Give nexus user permission to /opt/nexus and /opt/sonatype-work directory

   sudo chown -R nexus:nexus /opt/nexus 
   sudo chown -R nexus:nexus /opt/sonatype-work
   