# Introduction
AtomicBlog can be installed and run in a variety of environments. These instructions assume a Debian or Ubuntu based Linux distribution. I've used Debian 13 to test and devise the following instructions.

**Note that this is assuming you are installing to a local virtual machine or server. Additional changes and steps are required for Internet-facing servers.**

# Installing Dependencies
The necessary dependencies can be installed with the following shell command.

> sudo apt install apache2 php php-mysql php-gd mariadb-server git

# Setting Up MySQL
Firstly, enter the MySQL shell with the following command. If you happen to be logged in as root, you may omit the `sudo` in this and all commands in this tutorial.
> sudo mysql

Create a MySQL user for the software to use to interact with the database. Replace username with your username of choice, and replace password with a strong password.
> CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';

Create a database for the software to use.
> CREATE DATABASE AtomicBlog;

Give the user all permissions within the AtomicBlog database only.
> GRANT ALL PRIVILEGES ON AtomicBlog.* TO 'username'@'localhost';

Exit the MySQL shell.
> exit;

Finally, run the following terminal command and enter "y" to everything unless it tells you that you can safely enter "n". If the command isn't found, ignore this step.
> sudo mysql_secure_installation

# Setting Up Apache2
These instructions are for the most basic possible Apache2 setup. That is, no domain name, no SSL certificates, no HTTPS. Just a basic HTTP server that serves the AtomicBlog application.

Navigate to the WWW (world wide web) directory.
> cd /var/www

Create a directory for AtomicBlog.
> sudo mkdir atomic

Go to Apache2's site configuration directory.
> cd /etc/apache2/sites-available

Copy the default site configuration, naming the copy atomic.
> sudo cp 000-default.conf atomic.conf

Edit the configuration file. (you may also use vim or another editor if you are so inclined)
> sudo nano atomic.conf

Change `DocumentRoot` from `/var/www/html` to `/var/www/atomic`. Add the following just before the `</VirtualHost>` tag near the end of the file:

```
    <Directory /var/www/atomic>
        <IfModule mod_rewrite.c>
            RewriteEngine On
            RewriteCond %{REQUEST_FILENAME} !-f
            RewriteRule ^(.*)$ index.php?url=$1 [QSA,L]
        </IfModule>
    </Directory>
```

There is an .htaccess file which contains the same rewrite code, however Apache2 should ignore .htaccess files by default. We could enable them but for security reasons it's best not to. That file exists in AtomicBlog because many online PHP hosts don't allow one to configure Apache2 but do allow .htaccess files for that purpose.

Make sure your config is valid, if not, go back and make sure everything was typed in correctly.
> sudo apachectl configtest

We will need to enable the rewrite module with the following command.
> sudo a2enmod rewrite

Disable the default Apache2 webpage.
> sudo a2dissite 000-default

Enable our new AtomicBlog webpage.
> sudo a2ensite atomic

Reload Apache2 to apply the changes.
> sudo systemctl restart apache2

Go into the AtomicBlog directory.
> cd /var/www/atomic

Download AtomicBlog using git.
> sudo git clone https://github.com/rainier39/AtomicBlog .

If you need the .htaccess file for some reason, skip this step.
> sudo rm .htaccess

You may also remove the .git* files, and the README.md file if you wish.
> sudo rm -rf .git* README.md

Make the config and images directories readable and writable for all users.
> sudo chmod 777 config images

OR, for a hardened production setup:
> sudo chown www-data config images config/permissions.php

> sudo chgrp www-data config images config/permissions.php

> sudo chmod 755 config images

> sudo chmod 644 config/permissions.php

With this setup, root will own every file, and only the config and images directories will be writable to other users so that AtomicBlog can install and upload images, and manage the config.

# Installing AtomicBlog
Assuming you're on the same machine as AtomicBlog has been set up on, open your browser and navigate to `localhost`. You should see the AtomicBlog installer. Fill out the install form as desired, ensuring to use the MySQL user and database you created earlier in this guide. The SQL server will be `localhost`. After this, your blog should be installed and everything should be working smoothly.