[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" height="260" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/354a0627-c6a3-4db6-be07-63da6218c017">

**# Let's see the step by step by step guide on how to install tomcat on ubuntu.**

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

12. Now type **http://host-ip:8080** in your browser and you can see your tomcat running.

 
  
<img width="782" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/ef7045da-c36d-40ca-852b-b30e87393100">

13. Now if you will click on Manager App , you will get 403 Access Denied.

14. To mitigate the above error go inside webapps manager section by running below command
    

    `cd /opt/tomcat10/webapps/manager/META-INF`

15. Now edit context.xml by running below command
   

   `vim context.xml`

16. You will see something like 
    
    `<!--`
  `Licensed to the Apache Software Foundation (ASF) under one or more`
  `contributor license agreements.  See the NOTICE file distributed with`
  `this work for additional information regarding copyright ownership.`
  `The ASF licenses this file to You under the Apache License, Version 2.0`
  `(the "License"); you may not use this file except in compliance with`
  `the License.  You may obtain a copy of the License at`

      `http://www.apache.org/licenses/LICENSE-2.0`

  `Unless required by applicable law or agreed to in writing, software`
  `distributed under the License is distributed on an "AS IS" BASIS,`
  `WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.`
  `See the License for the specific language governing permissions and`
  `limitations under the License.`
`-->`
`<Context antiResourceLocking="false" privileged="true" >`
  `<CookieProcessor className="org.apache.tomcat.util.http.Rfc6265CookieProcessor"`
                   `sameSiteCookies="strict" />`
  `<Valve className="org.apache.catalina.valves.RemoteAddrValve"`
         `allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />`
  `<Manager sessionAttributeValueClassNameFilter="java\.lang\.(?:Boolean|Integer|Long|Number|String)|org\.apache\.catalina\.filters\.CsrfPreventionFilter\$LruCache(?:\)?|java\.util\.(?:Linked)?HashMap"/>`
`</Context>`

17. Now change Valve value to allow everything . So the edited version will be 


  ` <!--`
  `Licensed to the Apache Software Foundation (ASF) under one or more`
  `contributor license agreements.  See the NOTICE file distributed with`
  `this work for additional information regarding copyright ownership.`
  `The ASF licenses this file to You under the Apache License, Version 2.0`
  `(the "License"); you may not use this file except in compliance with`
  `the License.  You may obtain a copy of the License at`

      `http://www.apache.org/licenses/LICENSE-2.0`

  `Unless required by applicable law or agreed to in writing, software`
  `distributed under the License is distributed on an "AS IS" BASIS,`
  `WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.`
  `See the License for the specific language governing permissions and`
  `limitations under the License.`
`-->`
`<Context antiResourceLocking="false" privileged="true" >`
  `<CookieProcessor className="org.apache.tomcat.util.http.Rfc6265CookieProcessor"`
                   `sameSiteCookies="strict" />`
  `<Valve className="org.apache.catalina.valves.RemoteAddrValve"`
         `allow=".*" />`
  `<Manager sessionAttributeValueClassNameFilter="java\.lang\.(?:Boolean|Integer|Long|Number|String)|org\.apache\.catalina\.filters\.CsrfPreventionFilter\$LruCache(?:\)?|java\.util\.(?:Linked)?HashMap"/>`
`</Context>`

18. Now save the file. 

19. Saved context.xml looks like 

   
<img width="545" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/c1f8bb14-edfb-45d6-9516-5eb0676661dd">

20. Now if you will refresh your tomcat home page it will ask for credentials.

   
<img width="566" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/5375925c-4687-4afc-88d3-11aa0fc193c4">

21. Now move inside tomcat conf directory 
   

    `cd /opt/tomcat10/conf`

22. Now edit tomcat-users.xml file. Remove everything from the file and add below content.
     To remove everything 
     `>tomcat-users.xml`
     Now run 
     `vim tomcat-users.xml`

   and add below content and save and quit.

      `<tomcat-users>`
        `<role rolename="manager-gui"/>`
        `<user username="admin" password="admin" roles="manager-gui, manager-script, manager-admin, manager-status"/>`
     `</tomcat-users>`

23. Now refresh the page and use Username: admin and Password: admin. Now you should see a page like 

<img width="931" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/e708e582-d175-444e-903d-3b8aeeb459d6">

25. Now lets download a sample webapp inside webapp's directory
  
   [Hello World War file](https://raw.githubusercontent.com/aeimer/java-example-helloworld-war/master/dist/helloworld.war)
   

   Move inside webapp directory 
   `cd /opt/tomcat10/webapps`
and run
   `wget https://raw.githubusercontent.com/aeimer/java-example-helloworld-war/master/dist/helloworld.war`
 
and refresh your tomcat page. You should see something like 
<img width="480" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/5767e57a-fbe1-4145-8b5b-b17a6d5245e5">

Congratulation !!! Now your app is up and running. 
If you find these helpful please share this with your friends and Pls subscribe to our channel for more such awesome videos.
[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/d6703e74-5356-485e-8ce6-0e0f843e021c">

