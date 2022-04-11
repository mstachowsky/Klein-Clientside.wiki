NOTE: Do this after cloning the repo and recreating the [folder structure](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-up-Klein#folder-structure) but before the [config.ini is adjusted](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-up-Klein#the-configini-file).
## Setting up Nginx
### MacBook
1. If you haven’t already, download Homebrew by following the instructions on their website: https://brew.sh/
   * Use this tutorial if there is any trouble: https://www.youtube.com/watch?v=N-SDrN4G4lE&t=293s&ab_channel=ProgrammingKnowledge
   * At the end of the installation, there are two commands that you have to copy and paste into your terminal in order to use the ‘brew’ command.
2. Run `brew install nginx`
3. Nginx should now be running on port 8080. You can check this by going to http://localhost:8080.

### Windows
1. Go here and download the Mainline version of Nginx: http://nginx.org/en/docs/windows.html
   * Use this tutorial if there is any trouble: https://www.youtube.com/watch?v=C_0yEMHDm5w

### Ubuntu
1. Install Nginx by typing `sudo apt-get install nginx`
   * Use this [tutorial](https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-uwsgi-and-nginx-on-ubuntu-16-04#install-and-configure-nginx-as-a-reverse-proxy) in "Install and Configure Nginx as a Reverse Proxy"

## Installing Python3 (if you haven't already)
1. Install Python3 using this link: https://www.python.org/downloads/
   * Use this tutorial if there is any trouble: https://www.youtube.com/watch?v=uDbDIhR76H4
2. (Ubuntu) 
   i. `sudo apt-get install python3-pip`
   ii. `sudo apt-get install python-dev`

### Addition Setup Help
1. After launching the python setup click the add python to PATH checkbox and then customize the installation

![](https://tecadmin.net/wp-content/uploads/2016/07/install-python-2-300x186@2x.png)

2. Check all the boxes and click next

![](https://tecadmin.net/wp-content/uploads/2016/07/install-python-3-300x186@2x.png)

3. Check the install for all users box and click install

![](https://tecadmin.net/wp-content/uploads/2016/07/install-python-4-300x186@2x.png)

4. Click close

![](https://tecadmin.net/wp-content/uploads/2016/07/install-python-5-300x186@2x.png)

## Klein Folder Structure Continued
1. After following the folder structure steps [here](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-up-Klein) the Klein-Clientside folder should have 5 items: bookRoot, dev, serverside, dev, README, LICENCE
2. Create a new folder in the Klein-Clientside folder called Klein
3. Move all existing folders/files (bookRoot, dev, serverside, README, LICENCE) into Klein

### Klein Folder Structure in Server Computer
As of 2021-04-10, the folder structure of Klein in the server computer is:

Klein

    | - Assignment Editor
    | - Book Editor
    | - dev
    | - klein
    | - serverside
    | - README
    | - LICENCE

## Nginx Folder Structure
### MacBook
Unlike in Windows, where the nginx folders are all in one folder, nginx folders on a Macbook are located in different folders. 
1. Move the Klein-Clientside folder to `/opt/homebrew/Cellar/nginx/1.21.4` or whatever version of nginx you are using.
2. Move the index.html that was originally in `/opt/homebrew/var/www` into Klein-Clientside/Klein.
3. The nginx/1.21.4 folder should now have the following items: bin, CHANGES, Homebrew.mxcl.nginx.plist, Homebrew.nginx.service, html, INSTALL_RECEIPT.json, Klein-Clientside, LICENSE, README, share.

### Windows
1. Move all the Nginx folders/files into the Klein-Clientside
2. The Klein-Clientside should now have the following items: conf, contrib, docs, html, Klein, logs, temp, and nginx.exe

### Ubuntu
For Ubuntu, there are no folders necessary to allocate to the Klein folder. The reason is first since Nginx has to be installed within Ubuntu's default repositories, the Nginx folders in the Ubuntu OS are also located in different folders. Second, since the Nginx server is communicating with the UWSGI server, this means that there is no reason why the Nginx server should be communicating with the Django application directly. Thus, only configuring the Nginx server is required.

## Configuring Nginx

### MacBook
Open `/opt/homebrew/etc/nginx/nginx.conf` and edit the following lines:
```
server {
        listen       8080;
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        location / {
            root   html;
            index  index.html index.htm;
        }
```
to look like this:
```
server {
        listen       5000;
        server_name  localhost:5050;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        location / {
            root   Klein-Clientside/Klein;
            index  index.html index.htm;
        }
```
### Windows
Open conf/nginx.conf and edit the following lines:
```
server {
        listen       80;
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        location / {
            root   html;
            index  index.html index.htm;
        }
```
to look like this:
```
server {
        listen       5000;
        server_name  localhost:5050;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        location / {
            root   Klein;
            index  index.html index.htm;
        }
```
### Ubuntu
Create a server block configuration file using `sudo nano /etc/nginx/sites-available/{your project name}` and insert the following lines:
```
server {
    listen 5000;
    server_name {IP address of the server computer}:8000;

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root {the path to your project}
    }

    location / {
        include         uwsgi_params;
        uwsgi_pass      unix:/run/uwsgi/{your project name}.sock;
    }
}
```
Check the configuration syntax by typing: `sudo nginx -t` 

If there are no errors with the syntax, then restart your Nginx server to load the new configuration:
`sudo systemctl restart nginx`

Next, you need to link this server configuration file to Nginx's `sites-enabled` directory to enable them using
`sudo ln -s /etc/nginx/sites-available/{your project name} /etc/nginx/sites-enabled`

Finally, allow access to the Nginx server by typing:
```
sudo ufw delete allow 8080
sudo ufw allow 'Nginx Full'
```

## Updating the config.ini and Opening Books
1. Configure the config.ini file following the steps [here](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-up-Klein) 
   * NOTE: http is good for localhost but not for anything over the internet, to host the server using https, you will have to figure it out, otherwise it is recommended to use http.
2. After learning to create a book [here](https://github.com/mstachowsky/Klein-Clientside/wiki/Setting-Up-a-Book):
   * Run Nginx
   * Run UWSGI
   * Go to http://{The IP address of the server computer}:5000/static/BOOKS/{your project name}_dev/{your project name}.html to access the book
