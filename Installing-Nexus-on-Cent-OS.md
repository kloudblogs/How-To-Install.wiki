                             [KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" height="260" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/354a0627-c6a3-4db6-be07-63da6218c017">

![nexus](https://github.com/kloudblogs/How-To-Install/assets/166325087/04f7c3d3-8f79-4ce7-b5f3-6288dbe043fd)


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
 
   sudo cp -r * /opt/nexus

8. Create a user called nexus
  
   sudo adduser nexus

9. Give nexus user permission to /opt/nexus and /opt/sonatype-work directory

   sudo chown -R nexus:nexus /opt/nexus 

10. Go inside /opt/nexus/nexus-3.67.1-01/bin directory and edit nexus.rc file. Uncomment run_as_user and add 
        run_as_user="nexus". Save and quit.

  sudo vim nexus.rc

11. In the same directory /opt/nexus/nexus-3.67.1-01/bin edit nexus.vmoptions and add below content.

    -Xms2703m

-Xmx2703m

-XX:MaxDirectMemorySize=2703m

-XX:+UnlockDiagnosticVMOptions

-XX:+UnsyncloadClass

-XX:+LogVMOutput

-XX:LogFile=../sonatype-work/nexus3/log/jvm.log

-XX:-OmitStackTraceInFastThrow

-[Djava.net](http://djava.net/?trk=article-ssr-frontend-pulse_little-text-block).preferIPv4Stack=true

-Dkaraf.home=.

-Dkaraf.base=.

-Dkaraf.etc=etc/karaf

- -

Djava.util.logging.config.file=etc/karaf/[java.util.logging.properties](http://java.util.logging.properties/?trk=article-ssr-frontend-pulse_little-text-block)

-[Dkaraf.data](http://dkaraf.data/?trk=article-ssr-frontend-pulse_little-text-block)=/nexus/nexus-data

-[Djava.io](http://djava.io/?trk=article-ssr-frontend-pulse_little-text-block).tmpdir=../sonatype-work/nexus3/tmp

-Dkaraf.startLocalConsole=false


12. Now create a nexus service. Use the below command to create and edit a file inside /etc/systemd/system/nexus.service

    sudo vim /etc/systemd/system/nexus.service


    and add below content

$ [Unit]

Description=nexus service

After=network.target

[Service]
Type=forking

LimitNOFILE=65536

User=nexus

Group=nexus

ExecStart=/opt/nexus/nexus/bin/nexus start

ExecStop=/opt/nexus/nexus/bin/nexus stop

User=nexus

Restart=on-abort

[Install]

WantedBy=multi-user.target

13. Reload system manager by running below command

    sudo systemctl daemon-reload

14. Enable nexus service using below command

    sudo systemctl enable nexus

15. Start nexus
   
   sudo systemctl start nexus

16. Check the status of nexus service by running below command
    
  sudo systemctl status nexus

17. Open your favorite browser and type http:nexus-hot:8081