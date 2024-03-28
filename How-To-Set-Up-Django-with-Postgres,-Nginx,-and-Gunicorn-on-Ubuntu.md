CONTENTS

Prerequisites

Step 1 — Installing the Packages from the Ubuntu Repositories

Step 2 — Creating the PostgreSQL Database and User

Step 3 — Creating a Python Virtual Environment for your Project

Step 4 — Creating and Configuring a New Django Project

Step 5 — Completing Initial Project Setup

Step 6 — Testing Gunicorn’s Ability to Serve the Project


#### // TUTORIAL //

# How To Set Up Django with Postgres, Nginx, and Gunicorn

# on Ubuntu

Updated on February 6, 2024

```
DigitalOcean Managed PostgreSQL Database Django Nginx Ubuntu
```
```
ByErin Glass andJamon Camisso
```
Step 7 — Creating systemd Socket and Service Files for Gunicorn

Step 8 — Checking for the Gunicorn Socket File

Step 9 — Testing Socket Activation

Step 10 — Configure Nginx to Proxy Pass to Gunicorn

Step 11 — Troubleshooting Nginx and Gunicorn

Conclusion

```
English
```

## Introduction

Django is a powerful web framework that can help you get your Python application or
website off the ground. Django includes a simplified development server for testing your
code locally, but for anything even slightly production related, a more secure and powerful
web server is required.

In this guide, you will install and configure some components on Ubuntu 22.04 (or any other
supported Ubuntu version) to support and serve Django applications. You will be setting up
a PostgreSQL database instead of using the default SQLite database. You’ll configure the
Gunicorn application server to interface with your applications. You will then set up Nginx
to reverse proxy to Gunicorn, giving you access to its security and performance features to
serve your apps.

You will be installing Django within a virtual environment. Installing Django into an
environment specific to your project will allow your projects and their requirements to be
handled separately.

Once you have your database and application up and running, you will install and configure
the Gunicorn application server. This will serve as an interface to our application,
translating client requests from HTTP to Python calls that our application can process. You
will then set up Nginx in front of Gunicorn to take advantage of its high performance
connection handling mechanisms and its easy-to-implement security features.

Let’s get started.

# Prerequisites

In order to complete this guide, you need a server running Ubuntu, along with a non-root
user with privileges and an active firewall. For guidance on how to set these up,
please choose your distribution from this list and follow our Initial Server Setup Guide.

## Steps to Setup Django, Nginx & Gunicorn

```
Deploy your applications from GitHub using DigitalOcean App Platform. Let DigitalOcean
focus on scaling your app.
```
```
If you are using Ubuntu version 16.04 or below, we recommend you upgrade to a more latest
version since Ubuntu no longer supports these versions. This collection of guides will help
you in upgrading your Ubuntu version.
```
```
sudo
```

```
 Install the Packages from the Ubuntu Repositories
 Creating the PostgreSQL Database and User
 Create a Python Virtual Environment for Project
 Create and Configure New Django Project
 Complete Django Project Setup
 Test Gunicorn’s Ability to Serve the Project
 Creating Gunicorn systemd Socket and Service Files
 Check Gunicorn Socket File
 Testing Socket Activation
 Configure Nginx to Proxy Pass to Gunicorn
 Troubleshooting Nginx and Gunicorn
```
# Step 1 — Installing the Packages from the Ubuntu

# Repositories

To begin the process, you will download and install all of the items that you need from the
Ubuntu repositories. Later you will use the Python package manager to install
additional components.

First you need to update the local package index and then download and install the
packages. The packages that you install depend on which version of Python your project
will use.

If you are using Django with Python 3 , type:

This command will install a tool to create virtual environments for your Python projects, the
Python development files needed to build Gunicorn later, the Postgres database system
and the libraries needed to interact with it, and the Nginx web server.

# Step 2 — Creating the PostgreSQL Database and User

Now you can jump right in and create a database and database user for our Django
application.

By default, Postgres uses an authentication scheme called “peer authentication” for local
connections. Basically, this means that if the user’s operating system username matches a

```
pip
```
```
apt
```
```
$ sudo apt update
$ sudo apt install python3-venv python3-dev libpq-dev postgresql postgresql-contrib ngi
```
```
Copy
```

valid Postgres username, that user can login with no further authentication.

During the Postgres installation, an operating system user named was created to
correspond to the PostgreSQL administrative user. You need to use this user to
perform administrative tasks. You can use sudo and pass in the username with the
option.

Log into an interactive Postgres session by typing:

You will be given a PostgreSQL prompt where you can set up our requirements.

First, create a database for your project:

Next, create a database user for our project. Make sure to select a secure password:

Afterwards, you’ll modify a few of the connection parameters for the user that you just
created. This will speed up database operations so that the correct values do not have to
be queried and set each time a connection is established.

You will set the default character encoding to , which Django expects. You are also
setting the default transaction isolation scheme to “read committed”, which blocks reads
from uncommitted transactions. Lastly, you are setting the timezone. By default, Django
projects will be set to use. These are all recommendations from the Django project
itself:

```
postgres
postgres
-u
```
```
$ sudo -u postgres psql Copy
```
```
postgres=# CREATE DATABASE myproject; Copy
```
```
Note: Every Postgres statement must end with a semi-colon, so make sure that your
command ends with one if you are experiencing issues.
```
```
postgres=# CREATE USER myprojectuser WITH PASSWORD 'password'; Copy
```
```
UTF-
```
```
UTC
```
```
postgres=# ALTER ROLE myprojectuser SET client_encoding TO 'utf8';
postgres=# ALTER ROLE myprojectuser SET default_transaction_isolation TO 'read commit
postgres=# ALTER ROLE myprojectuser SET timezone TO 'UTC';
```
```
Copy
```

Now, you can give the new user access to administer the new database:

When you are finished, exit out of the PostgreSQL prompt by typing:

Postgres is now set up so that Django can connect to and manage its database information.

# Step 3 — Creating a Python Virtual Environment for your

# Project

Now that you have a database ready, you can begin getting the rest of your project
requirements. You will install the Python requirements within a virtual environment for
easier management.

First, create and change into a directory where your can keep your project files:

Within the project directory, create a Python virtual environment by typing:

This will create a directory called within your directory.
Inside, it will install a local version of Python and a local version of to manage
packages. You can use this virtual environment structure to install and configure an isolated
Python environment for any project that you want to create.

Before installing your project’s Python requirements, you will need to activate the virtual
environment. You can do that by typing:

```
postgres=# GRANT ALL PRIVILEGES ON DATABASE myproject TO myprojectuser; Copy
```
```
postgres=# \q Copy
```
```
$ mkdir ~/myprojectdir
$ cd ~/myprojectdir
```
```
Copy
```
```
$ python3 -m venv myprojectenv Copy
```
```
myprojectenv myprojectdir
pip
```

Your prompt should change to indicate that you are now operating within a Python virtual
environment. It will look something like this:.

With your virtual environment active, install Django, Gunicorn, and the PostgreSQL
adaptor with the local instance of :

You should now have all of the software needed to start a Django project.

# Step 4 — Creating and Conguring a New Django

# Project

With your Python components installed, you can now create the actual Django project files.

Since you already have a project directory, you will tell Django to install the files here. It will
create a second level directory with the actual code, which is normal, and place a
management script in this directory. The key to this is that you are defining the directory
explicitly instead of allowing Django to make decisions relative to our current directory:

At this point, your project directory ( in this example case) should have the
following content:

```
 A Django project management script.
 The Django project package. This should contain the
, , , , and files.
 The virtual environment directory you created earlier.
```
```
$ source myprojectenv/bin/activate Copy
```
```
(myprojectenv)user@host:~/myprojectdir$
```
```
psycopg
pip
```
```
Note: When the virtual environment is activated (when your prompt has
preceding it), use instead of , even if you are using Python 3. The virtual
environment’s copy of the tool is always named , regardless of the Python version.
```
```
(myprojectenv)
pip pip
pip
```
```
(myprojectenv) $ pip install django gunicorn psycopg2-binary Copy
```
```
(myprojectenv) $ django-admin startproject myproject ~/myprojectdir Copy
```
```
~/myprojectdir
```
```
~/myprojectdir/manage.py
~/myprojectdir/myproject/
__init__.py settings.py urls.py asgi.py wsgi.py
~/myprojectdir/myprojectenv/
```

The first thing you should do with your newly created project files is adjust the settings.
Open the settings file in your text editor:

Start by locating the directive. This defines a list of the server’s addresses or
domain names may be used to connect to the Django instance. Any incoming requests with
a Host header that is not in this list will raise an exception. Django requires that you set this
to prevent a certain class of security vulnerability.

In the square brackets, list the IP addresses or domain names that are associated with your
Django server. Each item should be listed in quotations with entries separated by a comma.
If you wish requests for an entire domain and any subdomains, prepend a period to the
beginning of the entry. In the snippet below, there are a few commented out examples used
to demonstrate:

Next, find the section that configures database access. It will start with. The
configuration in the file is for a SQLite database. You already created a PostgreSQL
database for our project, so you need to adjust the settings.

Change the settings with your PostgreSQL database information. You tell Django to use the
adapter that you installed with. You need to give the database name, the
database username, the database user’s password, and then specify that the database is
located on the local computer. You can leave the setting as an empty string:

```
(myprojectenv) $ nano ~/myprojectdir/myproject/settings.py Copy
```
```
ALLOWED_HOSTS
```
```
Note: Be sure to include as one of the options since you will be proxying
connections through a local Nginx instance.
```
```
localhost
```
...
# The simplest case: just add the domain name(s) and IP addresses of your Django server
# ALLOWED_HOSTS = [ 'example.com', '203.0.113.5']
# To respond to 'example.com' and any subdomains, start the domain with a dot
# ALLOWED_HOSTS = ['.example.com', '203.0.113.5']
ALLOWED_HOSTS = ['your_server_domain_or_IP', 'second_domain_or_IP',.. ., 'localho

```
DATABASES
```
```
psycopg2 pip
```
```
PORT
```
```
~/myprojectdir/myproject/settings.py
```
```
~/myprojectdir/myproject/settings.py
```

Next, move down to the bottom of the file and add a setting indicating where the static files
should be placed. This is necessary so that Nginx can handle requests for these items. The
following line tells Django to place them in a directory called in the base project
directory:

Save and close the file when you are finished.

# Step 5 — Completing Initial Project Setup

Now, you can migrate the initial database schema to our PostgreSQL database using the
management script:

...

```
DATABASES = {
'default': {
'ENGINE': 'django.db.backends.postgresql_psycopg2',
'NAME': 'myproject',
'USER': 'myprojectuser',
'PASSWORD': 'password',
'HOST': 'localhost',
'PORT': '',
}
}
```
...

```
static
```
...
STATIC_URL = 'static/'

```
# Default primary key field type
# https://docs.djangoproject.com/en/4.0/ref/settings/#default-auto-field
```
```
DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'
```
```
import os
STATIC_ROOT = os.path.join(BASE_DIR, 'static/')
```
```
(myprojectenv) $ ~/myprojectdir/manage.py makemigrations Copy
```
```
~/myprojectdir/myproject/settings.py
```

Create an administrative user for the project by typing:

You will have to select a username, provide an email address, and choose and confirm a
password.

You can collect all of the static content into the directory location that you configured by
typing:

You will have to confirm the operation. The static files will then be placed in a directory
called within your project directory.

If you followed the initial server setup guide, you should have a UFW firewall protecting
your server. In order to test the development server, you need to allow access to the port
you’ll be using.

Create an exception for port 8000 by typing:

Finally, you can test out your project by starting up the Django development server with
this command:

In your web browser, visit your server’s domain name or IP address followed by :

You should receive the default Django index page:

```
(myprojectenv) $ ~/myprojectdir/manage.py migrate
```
```
(myprojectenv) $ ~/myprojectdir/manage.py createsuperuser Copy
```
```
(myprojectenv) $ ~/myprojectdir/manage.py collectstatic Copy
```
```
static
```
```
(myprojectenv) $ sudo ufw allow 8000 Copy
```
```
(myprojectenv) $ ~/myprojectdir/manage.py runserver 0.0.0.0:8000 Copy
```
```
:
```
```
http://server_domain_or_IP:
```

If you append to the end of the URL in the address bar, you will be prompted for the
administrative username and password you created with the command:

After authenticating, you can access the default Django admin interface:

```
/admin
createsuperuser
```
```
Tutorials Questions Learning Paths For Businesses Product Docs Soc
```
```
Blog
```
```
Docs
```
```
Get Support
```
```
Contact Sales
```
```
Products
```
```
Solutions
```
```
Developers
```
```
Businesses
```
```
Pricing
```
```
Log in Sign up
```

When you are finished exploring, hit CTRLC in the terminal window to shut down the
development server.

# Step 6 — Testing Gunicorn’s Ability to Serve the

# Project

The last thing you need to do before leaving your virtual environment is test Gunicorn to
make sure that it can serve the application. You can do this by entering the project
directory and using to load the project’s WSGI module:

This will start Gunicorn on the same interface that the Django development server was
running on. You can go back and test the app again in your browser.

You passed Gunicorn a module by specifying the relative directory path to Django’s
file, which is the entry point to your application, using Python’s module syntax. Inside of this
file, a function called is defined, which is used to communicate with the
application. To learn more about the WSGI specification, click here.

When you are finished testing, hit CTRLC in the terminal window to stop Gunicorn.

You’re now finished configuring your Django application. You can back out of our virtual
environment by typing:

```
gunicorn
```
```
(myprojectenv) $ cd ~/myprojectdir
(myprojectenv) $ gunicorn --bind 0.0.0.0:8000 myproject.wsgi
```
```
Copy
```
```
Note: The admin interface will not have any of the styling applied since Gunicorn does not
know how to find the static CSS content responsible for this.
```
```
wsgi.py
```
```
application
```

The virtual environment indicator in your prompt will be removed.

# Step 7 — Creating systemd Socket and Service Files for

# Gunicorn

You have tested that Gunicorn can interact with our Django application, but you should now
implement a more robust way of starting and stopping the application server. To
accomplish this, you’ll make systemd service and socket files.

The Gunicorn socket will be created at boot and will listen for connections. When a
connection occurs, systemd will automatically start the Gunicorn process to handle the
connection.

Start by creating and opening a systemd socket file for Gunicorn with privileges:

Inside, you will create a section to describe the socket, a section to define
the socket location, and an section to make sure the socket is created at the
right time:

Save and close the file when you are finished.

Next, create and open a systemd service file for Gunicorn with privileges in your text
editor. The service filename should match the socket filename with the exception of the
extension:

```
(myprojectenv) $ deactivate Copy
```
```
sudo
```
```
$ sudo nano /etc/systemd/system/gunicorn.socket Copy
```
```
[Unit] [Socket]
[Install]
```
```
[Unit]
Description=gunicorn socket
```
```
[Socket]
ListenStream=/run/gunicorn.sock
```
```
[Install]
WantedBy=sockets.target
```
```
sudo
```
```
/etc/systemd/system/gunicorn.socket
```

Start with the section, which is used to specify metadata and dependencies. Put a
description of the service here and tell the init system to only start this after the
networking target has been reached. Because your service relies on the socket from the
socket file, you need to include a directive to indicate that relationship:

Next, you’ll open up the section. Specify the user and group that you want to
process to run under. You will give your regular user account ownership of the process
since it owns all of the relevant files. You’ll give group ownership to the group so
that Nginx can communicate easily with Gunicorn.

Then you’ll map out the working directory and specify the command to use to start the
service. In this case, you have to specify the full path to the Gunicorn executable, which is
installed within our virtual environment. You will then bind the process to the Unix socket
you created within the directory so that the process can communicate with Nginx.
You log all data to standard output so that the process can collect the Gunicorn
logs. You can also specify any optional Gunicorn tweaks here. For example, you specified 3
worker processes in this case:

```
$ sudo nano /etc/systemd/system/gunicorn.service Copy
```
```
[Unit]
```
```
Requires
```
```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target
```
```
[Service]
```
```
www-data
```
```
/run
journald
```
```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target
```
```
[Service]
User=sammy
Group=www-data
WorkingDirectory=/home/sammy/myprojectdir
ExecStart=/home/sammy/myprojectdir/myprojectenv/bin/gunicorn \
--access-logfile - \
--workers 3 \
```
```
/etc/systemd/system/gunicorn.service
```
```
/etc/systemd/system/gunicorn.service
```

Finally, you’ll add an section. This will tell systemd what to link this service to if
you enable it to start at boot. You want this service to start when the regular multi-user
system is up and running:

With that, your systemd service file is complete. Save and close it now.

You can now start and enable the Gunicorn socket. This will create the socket file at
now and at boot. When a connection is made to that socket, systemd
will automatically start the to handle it:

You can confirm that the operation was successful by checking for the socket file.

# Step 8 — Checking for the Gunicorn Socket File

Check the status of the process to find out whether it was able to start:

```
--bind unix:/run/gunicorn.sock \
myproject.wsgi:application
```
```
[Install]
```
```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target
```
```
[Service]
User=sammy
Group=www-data
WorkingDirectory=/home/sammy/myprojectdir
ExecStart=/home/sammy/myprojectdir/myprojectenv/bin/gunicorn \
--access-logfile - \
--workers 3 \
--bind unix:/run/gunicorn.sock \
myproject.wsgi:application
```
```
[Install]
WantedBy=multi-user.target
```
```
/run/gunicorn.sock
gunicorn.service
```
```
$ sudo systemctl start gunicorn.socket
$ sudo systemctl enable gunicorn.socket
```
```
Copy
```
```
/etc/systemd/system/gunicorn.service
```

You should receive an output like this:

Next, check for the existence of the file within the directory:

If the command indicated that an error occurred or if you do not find the
file in the directory, it’s an indication that the Gunicorn socket was not able to
be created correctly. Check the Gunicorn socket’s logs by typing:

Take another look at your file to fix any problems
before continuing.

# Step 9 — Testing Socket Activation

Currently, if you’ve only started the unit, the will not be
active yet since the socket has not yet received any connections. You can check this by
typing:

```
$ sudo systemctl status gunicorn.socket Copy
```
```
Output
● gunicorn.socket - gunicorn socket
Loaded: loaded (/etc/systemd/system/gunicorn.socket; enabled; vendor preset: enable
Active: active (listening) since Mon 2022-04-18 17:53:25 UTC; 5s ago
Triggers: ● gunicorn.service
Listen: /run/gunicorn.sock (Stream)
CGroup: /system.slice/gunicorn.socket
```
```
Apr 18 17:53:25 django systemd[1]: Listening on gunicorn socket.
```
```
gunicorn.sock /run
```
```
$ file /run/gunicorn.sock Copy
```
```
Output
/run/gunicorn.sock: socket
```
systemctl status
gunicorn.sock

```
$ sudo journalctl -u gunicorn.socket Copy
```
```
/etc/systemd/system/gunicorn.socket
```
```
gunicorn.socket gunicorn.service
```

To test the socket activation mechanism, you can send a connection to the socket through
by typing:

You should receive the HTML output from your application in the terminal. This indicates
that Gunicorn was started and was able to serve your Django application. You can verify
that the Gunicorn service is running by typing:

```
$ sudo systemctl status gunicorn Copy
```
```
Output
○ gunicorn.service - gunicorn daemon
Loaded: loaded (/etc/systemd/system/gunicorn.service; disabled; vendor preset: enab
Active: inactive (dead)
TriggeredBy: ● gunicorn.socket
```
curl

```
$ curl --unix-socket /run/gunicorn.sock localhost Copy
```
```
$ sudo systemctl status gunicorn Copy
```
```
Output
● gunicorn.service - gunicorn daemon
Loaded: loaded (/etc/systemd/system/gunicorn.service; disabled; vendor preset: enab
Active: active (running) since Mon 2022-04-18 17:54:49 UTC; 5s ago
TriggeredBy: ● gunicorn.socket
Main PID: 102674 (gunicorn)
Tasks: 4 (limit: 4665)
Memory: 94.2M
CPU: 885ms
CGroup: /system.slice/gunicorn.service
├─102674 /home/sammy/myprojectdir/myprojectenv/bin/python3 /home/sammy/mypr
├─102675 /home/sammy/myprojectdir/myprojectenv/bin/python3 /home/sammy/mypr
├─102676 /home/sammy/myprojectdir/myprojectenv/bin/python3 /home/sammy/mypr
└─102677 /home/sammy/myprojectdir/myprojectenv/bin/python3 /home/sammy/mypr
```
```
Apr 18 17:54:49 django systemd[1]: Started gunicorn daemon.
Apr 18 17:54:49 django gunicorn[102674]: [2022-04-18 17:54:49 +0000] [102674] [INFO] Sta
Apr 18 17:54:49 django gunicorn[102674]: [2022-04-18 17:54:49 +0000] [102674] [INFO] Lis
Apr 18 17:54:49 django gunicorn[102674]: [2022-04-18 17:54:49 +0000] [102674] [INFO] Usi
Apr 18 17:54:49 django gunicorn[102675]: [2022-04-18 17:54:49 +0000] [102675] [INFO] Boo
```

If the output from or the output of indicates that a problem
occurred, check the logs for additional details:

Check your file for problems. If you make changes to
the file, reload the daemon to reread the service
definition and restart the Gunicorn process by typing:

Make sure you troubleshoot the above issues before continuing.

# Step 10 — Congure Nginx to Proxy Pass to Gunicorn

Now that Gunicorn is set up, you need to configure Nginx to pass traffic to the process.

Start by creating and opening a new server block in Nginx’s directory:

Inside, open up a new server block. You will start by specifying that this block should listen
on the normal port 80 and that it should respond to your server’s domain name or IP
address:

```
Apr 18 17:54:49 django gunicorn[102676]: [2022-04-18 17:54:49 +0000] [102676] [INFO] Boo
Apr 18 17:54:50 django gunicorn[102677]: [2022-04-18 17:54:50 +0000] [102677] [INFO] Boo
Apr 18 17:54:50 django gunicorn[102675]: - - [18/Apr/2022:17:54:50 +0000] "GET / HTTP/
```
```
curl systemctl status
```
```
$ sudo journalctl -u gunicorn Copy
```
```
/etc/systemd/system/gunicorn.service
/etc/systemd/system/gunicorn.service
```
```
$ sudo systemctl daemon-reload
$ sudo systemctl restart gunicorn
```
```
Copy
```
```
sites-available
```
```
$ sudo nano /etc/nginx/sites-available/myproject Copy
```
```
server {
listen 80;
server_name server_domain_or_IP;
}
```
```
/etc/nginx/sites-available/myproject
```

Next, you will tell Nginx to ignore any problems with finding a favicon. You will also tell it
where to find the static assets that you collected in your directory.
All of these files have a standard URI prefix of “/static”, so you can create a location block to
match those requests:

Finally, create a block to match all other requests. Inside of this location,
you’ll include the standard file included with the Nginx installation and then
pass the traffic directly to the Gunicorn socket:

Save and close the file when you are finished. Now, you can enable the file by linking it to
the directory:

```
~/myprojectdir/static
```
```
server {
listen 80;
server_name server_domain_or_IP;
```
```
location = /favicon.ico { access_log off; log_not_found off; }
location /static/ {
root /home/sammy/myprojectdir;
}
}
```
```
location / {}
proxy_params
```
```
server {
listen 80;
server_name server_domain_or_IP;
```
```
location = /favicon.ico { access_log off; log_not_found off; }
location /static/ {
root /home/sammy/myprojectdir;
}
```
```
location / {
include proxy_params;
proxy_pass http://unix:/run/gunicorn.sock;
}
}
```
```
sites-enabled
```
```
$ sudo ln -s /etc/nginx/sites-available/myproject /etc/nginx/sites-enabled Copy
```
```
/etc/nginx/sites-available/myproject
```
```
/etc/nginx/sites-available/myproject
```

Test your Nginx configuration for syntax errors by typing:

If no errors are reported, go ahead and restart Nginx by typing:

Finally, you need to open up your firewall to normal traffic on port 80. Since you no longer
need access to the development server, you can remove the rule to open port 8000 as well:

You should now be able to go to your server’s domain or IP address to view your
application.

# Step 11 — Troubleshooting Nginx and Gunicorn

If this last step does not show your application, you will need to troubleshoot your
installation.

## Nginx Is Showing the Default Page Instead of the Django Application

If Nginx displays the default page instead of proxying to your application, it usually means
that you need to adjust the within the
file to point to your server’s IP address or domain name.

```
$ sudo nginx -t Copy
```
```
$ sudo systemctl restart nginx Copy
```
```
$ sudo ufw delete allow 8000
$ sudo ufw allow 'Nginx Full'
```
```
Copy
```
```
Note: After configuring Nginx, the next step should be securing traffic to the server using
SSL/TLS. This is important because without it, all information, including passwords are sent
over the network in plain text.
```
```
If you have a domain name, the easiest way to get an SSL certificate to secure your traffic is
using Let’s Encrypt. Follow this guide for Ubuntu 22.04 / Ubuntu 20.04 / Ubuntu 18.04 to set
up Let’s Encrypt with Nginx on Ubuntu 22.04. Follow the procedure using the Nginx server
block you created in this guide.
```
```
server_name /etc/nginx/sites-available/myproject
```

Nginx uses the to determine which server block to use to respond to requests.
If you receive the default Nginx page, it is a sign that Nginx wasn’t able to match the
request to a sever block explicitly, so it’s falling back on the default block defined in
.

The in your project’s server block must be more specific than the one in the
default server block to be selected.

## Nginx Is Displaying a 502 Bad Gateway Error Instead of the Django

## Application

A 502 error indicates that Nginx is unable to successfully proxy the request. A wide range
of configuration problems express themselves with a 502 error, so more information is
required to troubleshoot properly.

The primary place to look for more information is in Nginx’s error logs. Generally, this will tell
you what conditions caused problems during the proxying event. Follow the Nginx error
logs by typing:

Now, make another request in your browser to generate a fresh error (try refreshing the
page). You should receive a fresh error message written to the log. If you look at the
message, it should help you narrow down the problem.

You might receive the following message:

This indicates that Nginx was unable to find the file at the given location. You
should compare the location defined within
file to the actual location of the file generated by the
systemd unit.

If you cannot find a file within the directory, it generally means that the
systemd socket file was unable to create it. Go back to the section on checking for the
Gunicorn socket file to step through the troubleshooting steps for Gunicorn.

```
server_name
```
```
/etc/nginx/sites-available/default
```
```
server_name
```
```
$ sudo tail -F /var/log/nginx/error.log Copy
```
```
connect() to unix:/run/gunicorn.sock failed (2: No such file or directory)
```
gunicorn.sock
proxy_pass /etc/nginx/sites-
available/myproject gunicorn.sock
gunicorn.socket

```
gunicorn.sock /run
```
```
connect() to unix:/run/gunicorn.sock failed (13: Permission denied)
```

This indicates that Nginx was unable to connect to the Gunicorn socket because of
permissions problems. This can happen when the procedure is followed using the root user
instead of a user. While systemd is able to create the Gunicorn socket file, Nginx is
unable to access it.

This can happen if there are limited permissions at any point between the root directory ( )
the file. You can review the permissions and ownership values of the socket
file and each of its parent directories by passing the absolute path to your socket file to the
command:

The output displays the permissions of each of the directory components. By looking at the
permissions (first column), owner (second column) and group owner (third column), you
can figure out what type of access is allowed to the socket file.

In the above example, the socket file and each of the directories leading up to the socket
file have world read and execute permissions (the permissions column for the directories
end with instead of ). The Nginx process should be able to access the socket
successfully.

If any of the directories leading up to the socket do not have world read and execute
permission, Nginx will not be able to access the socket without allowing world read and
execute permissions or making sure group ownership is given to a group that Nginx is a
part of.

## Django Is Displaying: “could not connect to server: Connection

## refused”

One message that you may receive from Django when attempting to access parts of the
application in the web browser is:

```
sudo
```
```
/
gunicorn.sock
```
```
namei
```
```
$ namei -l /run/gunicorn.sock Copy
```
```
Output
f: /run/gunicorn.sock
drwxr-xr-x root root /
drwxr-xr-x root root run
srw-rw-rw- root root gunicorn.sock
```
```
r-x ---
```
```
OperationalError at /admin/login/
could not connect to server: Connection refused
```

This indicates that Django is unable to connect to the Postgres database. Make sure that
the Postgres instance is running by typing:

If it is not, you can start it and enable it to start automatically at boot (if it is not already
configured to do so) by typing:

If you are still having issues, make sure the database settings defined in the
file are correct.

## Further Troubleshooting

For additional troubleshooting, the logs can help narrow down root causes. Check each of
them in turn and look for messages indicating problem areas.

The following logs may be helpful:

```
Check the Nginx process logs by typing:
Check the Nginx access logs by typing:
Check the Nginx error logs by typing:
Check the Gunicorn application logs by typing:
Check the Gunicorn socket logs by typing:
```
As you update your configuration or application, you will likely need to restart the
processes to adjust to your changes.

If you update your Django application, you can restart the Gunicorn process to pick up the
changes by typing:

```
Is the server running on host "localhost" (127.0.0.1) and accepting
TCP/IP connections on port 5432?
```
```
$ sudo systemctl status postgresql Copy
```
```
$ sudo systemctl start postgresql
$ sudo systemctl enable postgresql
```
```
Copy
```
~/myprojectdir/myproject/settings.py

```
sudo journalctl -u nginx
sudo less /var/log/nginx/access.log
sudo less /var/log/nginx/error.log
sudo journalctl -u gunicorn
sudo journalctl -u gunicorn.socket
```
```
$ sudo systemctl restart gunicorn Copy
```

If you change Gunicorn socket or service files, reload the daemon and restart the process
by typing:

If you change the Nginx server block configuration, test the configuration and then Nginx
by typing:

These commands are helpful for picking up changes as you adjust your configuration.

# Conclusion

In this guide, you set up a Django project in its own virtual environment. You configured
Gunicorn to translate client requests so that Django can handle them. Afterwards, you set
up Nginx to act as a reverse proxy to handle client connections and serve the correct
project depending on the client request.

Django makes creating projects and applications simple by providing many of the common
pieces, allowing you to focus on the unique elements. By leveraging the general tool chain
described in this article, you can easily serve the applications you create from a single
server.

```
$ sudo systemctl daemon-reload
$ sudo systemctl restart gunicorn.socket gunicorn.service
```
```
Copy
```
```
$ sudo nginx -t && sudo systemctl restart nginx Copy
```
```
Thanks for learning with the DigitalOcean Community. Check out our offerings for
compute, storage, networking, and managed databases.
```
```
Learn more about us
```

## Still looking for an answer? Ask a question

```
Search for more help
```
## Was this helpful? Yes No

# 1 Comments

# About the authors

### Erin Glass Author

### Senior Manager, DevEd

### Jamon Camisso Author

### Easha Abid Editor

### Technical Writer

```
Open source advocate and lover of education, culture, and community.
```
## Comments


This textbox defaults to usingMarkdownto format your answer.

You can type!refin this text area to quickly search our full set oftutorials, documentation
& marketplace offerings and insert the link!

```
Sign In or Sign Up to Comment
```
```
This work is licensed under a Creative Commons Attribution-NonCommercial- ShareAlike 4.0
International License.
```
```
Leave a comment
```
```
Show replies Reply
```
```
8535299 f 548647239 fc 2 aea 66103 f 6 • March 13, 2024
```
```
I have trouble loading my static files following this instruction. Am I the only one?
```
Popular Topics

Ubuntu

```
Try DigitalOcean for free
Click below to sign up and get$ 200 of creditto try our products over 60 days!
```
```
Sign up
```

```
Congratulations on unlocking the whale ambience easter egg! Click the whale button in
the bottom left of your screen to toggle some ambient whale noises while you read.
Thank you to theGlacier Bay National Park & PreserveandMerrick 079 for the sounds
behind this easter egg.
Interested in whales, protecting them, and their connection to helping prevent climate
change? We recommend checking out theWhale and Dolphin Conservation.
```
Reset easter egg to be discovered again / Permanently dismiss and hide easter egg

```
Linux Basics
JavaScript
Python
MySQL
Docker
Kubernetes
```
```
All tutorials
```
```
Talk to an expert 
```

# Get our biweekly newsletter

Sign up for Infrastructure as a Newsletter.

Sign up


# Hollie's Hub for Good

Working on improving health and education, reducing inequality, and spurring
economic growth? We'd like to help.

Learn more


## Featured on Community

## DigitalOcean Products

# Become a contributor

Get paid to write technical tutorials and select a tech-focused charity to receive a
matching donation.

Learn more

```
Kubernetes Course Learn Python 3 Machine Learning in Python
```
```
Getting started with Go Intro to Kubernetes
```
```
Cloudways Virtual Machines Managed Databases Managed Kubernetes
```
```
Block Storage Object Storage Marketplace VPC Load Balancers
```

# Welcome to the developer

# cloud

DigitalOcean makes it simple to launch in
the cloud and scale up as you grow —
whether you're running one virtual machine
or ten thousand.

Learn more

## Get started for free

```
Sign up and get $ 200 in credit for your first 60 days with DigitalOcean.
```
```
Get started
```
```
This promotional offer applies to new accounts only.
```
### Company

### Products

### Community

### Solutions


### Contact

```
© 2024 DigitalOcean, LLC. Sitemap. Cookie Preferences
```

