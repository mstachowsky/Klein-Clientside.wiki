# Installing the UWSGI server

Please refer to this [article](https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-uwsgi-and-nginx-on-ubuntu-16-04#setting-up-the-uwsgi-application-server) for more help.

For Ubuntu, install the UWSGI server from Ubuntu's default repositories:
`sudo -H pip install uwsgi`

# Configuring UWSGI server

First, create a folder to store the configuration files:
`sudo mkdir -p /etc/uwsgi/sites`

Then, type this into the .ini file that you created in the /etc/uwsgi/sites folder:
```
[uwsgi]
project = {your project name}
uid = {your user name}
base = /home/%(uid)

chdir = %(base)/%(project)
home = %(base)/Env/%(project)
module = %(project).wsgi:application

master = true
processes = 5

socket = /run/uwsgi/%(project).sock
chown-socket = %(uid):www-data
chmod-socket = 660
vacuum = true
```

This will create a socket file in the Klein folder, which is much more secure than using a network port.

To automatically start uWSGI at boot, we will need to create a systemd unit file to manage the uWSGI emperor process.

Create the file in the `/etc/systemd/system` directory, as such:
`sudo nano /etc/systemd/system/uwsgi.service`

Fill the file with this information:
```
[Unit]
Description=uWSGI Emperor service

[Service]
ExecStartPre=/bin/bash -c 'mkdir -p /run/uwsgi; chown {your user name}:www-data /run/uwsgi'
ExecStart=/usr/local/bin/uwsgi --emperor /etc/uwsgi/sites
Restart=always
KillSignal=SIGQUIT
Type=notify
NotifyAccess=all

[Install]
WantedBy=multi-user.target
```

# Configuring Django Applications
In the settings.py file in Klein or the Django application, there is a list called `ALLOWED_HOSTS`. This allows any domain name or IP in the list to connect with the Django instance.

Make sure to put in the domain name or IP of the corresponding server computer, so that the uWSGI server is able to access the Django application.
`ALLOWED_HOSTS = ['your_server_domain_or_IP', 'second_domain_or_IP', . . .]` 

Next, make sure to reference the path of the static folder for the django application. 
For example, the path to the static folder of Klein is:

Klein

    |- klein
         |- statics

Therefore, in the settings.py file, the `STATIC_ROOT` would be:
`STATIC_ROOT = os.path.join(BASE_DIR, 'klein/static/')`

# Running uWSGI server
After configuring the uWSGI and hopefully, the Nginx servers, you should now be able to connect the two by starting the uWSGI server.
`sudo systemctl start uwsgi`

Check by using `http://{your IP address}:5000`. 
The Nginx default page shouldn't appear, but an error page showing `Page not Found` should.

![Screen Shot 2022-04-10 at 11 52 02 PM (2)](https://user-images.githubusercontent.com/91574987/162662423-c6cbdeb9-3921-4d4e-b615-36b7a6d64a82.png)
If you see this page, then you have successfully connected the Nginx server with the uWSGI server.

If not, please refer to this [article](https://www.digitalocean.com/community/tutorials/how-to-serve-django-applications-with-uwsgi-and-nginx-on-ubuntu-16-04#troubleshooting-nginx-and-uwsgi) for troubleshooting.
