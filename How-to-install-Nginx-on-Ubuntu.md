[KloudBlogs Youtube](https://www.youtube.com/channel/UC20BeSrJP2LOrrfKbvxN8dQ)

<img width="821" height="260" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/354a0627-c6a3-4db6-be07-63da6218c017">

**In this document we will see a step by step guide on how to install Nginx on Ubuntu OS**

**What is Nginx?**

Nginx is a high-performance web server and reverse proxy server. It's known for its speed, reliability, and scalability, making it popular for serving web content and handling high-traffic websites. When used as a reverse proxy, Nginx sits between clients and backend servers, forwarding client requests to the appropriate backend servers and returning the responses to clients.

<img width="621" align="center" height="160" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/b8d393ea-b1e9-4df0-a273-543d9e69aed4">


1. Launch and login to your Ubuntu Server.

2. Update the repositories using below command

      sudo apt-get update

3. Install Nginx using below command
      sudo apt-get install nginx

4. Check if nginx service is enabled using below command

    sudo systemctl is-enabled nginx

5. Check the status of nginx service using below command

    sudo systemctl status nginx

6. Create a server block configuration for your backend target by running below commands. In this example we are creating a proxy for our backend service SonarQube which is running at port 9000.

    sudo vim /etc/nginx/sites-available/sonarqube.conf

  This will open a blank file. Now add below content to the file then save and quit.

server {

    listen 80;
    server_name sonar.your-dmoan.io;
    access_log /var/log/nginx/sonar.access.log;
    error_log /var/log/nginx/sonar.error.log;
    proxy_buffers 16 64k;
    proxy_buffer_size 128k;

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto http;
    }
}

activate the server block configuration 'sonarqube.conf' by creating a symlink of that file to the '/etc/nginx/sites-enabled' directory. Then, verify your Nginx configuration files.

sudo ln -s /etc/nginx/sites-available/sonarqube.conf /etc/nginx/sites-enabled/

 7. Test the nginx syntax error by following below command

    sudo nginx -t

    If syntax is correct you will see a output like below

     
<img width="454" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/49de9ca8-11cc-417d-8685-e288135e1d16">

 8. Enable nginx service

    sudo systemctl enable nginx.service

 9. Configure the Uncomplicated Firewall (UFW) on a Linux system to allow incoming TCP traffic on ports 80, 9000, and 9001. 

   sudo ufw allow 80,9000,9001/tcp

 10. Reload nginx
     sudo systemctl reload nginx

11. Now open your favourite browser and type http://your-ip. If you see something like below then your nginx webserver is up and running

<img width="641" alt="image" src="https://github.com/kloudblogs/How-To-Install/assets/166325087/a6173a57-41b8-418a-b1fd-74df6f6ed539">


