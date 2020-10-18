## Network Assignments

AWS Hostname: https://ec2-3-88-28-219.compute-1.amazonaws.com

## Discord Public Facing Credentials

Client ID: 767454615443734589
Public Key: e7d723fcd83974ac9b4b5dc294b87d68b81b8d7d60459411db991b579c8d41c4

# Configuration
## AWS Instance (https://ec2-3-88-28-219.compute-1.amazonaws.com)
### Initial Configuration and Prerequisites (The following commands were ran with root privileges) [Reference 1](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-20-04) [Reference 2](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-18-04)
Install Apache 
* `apt update`
* `apt install apache2`

Install and Configure MySQL
* `apt install mysql-server`
* `mysql_secure_installation`
* `mysql -u root -p`

Within MySQL
* `CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;`
* `CREATE USER 'wordpressuser'@'%' IDENTIFIED WITH mysql_native_password BY 'password';`
* `GRANT ALL ON wordpress.* TO 'wordpressuser'@'%';`
* `FLUSH PRIVILEGES;`
* `EXIT;`

Install PHP
* `apt install php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip`

Validate PHP Version
* `php -v`

Create Self Signed SSL Certificate
* `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt`
* `vim /etc/apache2/conf-available/ssl-params.conf` [ssl-params.conf](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%204%20Files/ssl-params.conf)
* `vim /etc/apache2/sites-available/default-ssl.conf` [default-ssl.conf](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%204%20Files/default-ssl.conf)
* `vim /etc/apache2/sites-available/000-default.conf` [000-default.conf](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%204%20Files/000-default.conf)

Firewall Modifications
* `ufw allow 'Apache Full'`

mod_ssl configurations
* `a2enmod ssl`
* `a2enmod headers`
* `a2ensite default-ssl`
* `a2enconf ssl-params`
* `a2enmod rewrite`

Test and Apply Changes
* `apache2ctl configtest`
* `systemctl restart apache2`

Set New Root Directory for Wordpress
* `mkdir /var/www/wordpress`
* `vim /etc/apache2/sites-available/wordpress.conf` [wordpress.conf](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%204%20Files/wordpress.conf)

### Install and Configure Wordpress [Reference](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-ubuntu-20-04-with-a-lamp-stack)

Download Wordpress
* `cd /tmp`
* `curl -O https://wordpress.org/latest.tar.gz`
* `tar xzvf latest.tar.gz`
* `touch /tmp/wordpress/.htaccess`
* `mkdir /tmp/wordpress/wp-content/upgrade`
* `cp -a /tmp/wordpress/. /var/www/wordpress`

Configuring Wordpress
* `chown -R www-data:www-data /var/www/wordpress`
* `find /var/www/wordpress/ -type d -exec chmod 750 {} \;`
* `find /var/www/wordpress/ -type f -exec chmod 640 {} \;`
* `curl -s https://api.wordpress.org/secret-key/1.1/salt/`
* `vim /var/www/wordpress/wp-config.php` [Sanitized Version of wp-config.php](https://github.com/Alex-Champ/Tech-Journal/blob/master/Project%204%20Files/wp-config.php)

### Configure Discord OAuth [Reference](https://plugins.miniorange.com/guide-to-configure-discord-as-oauth-server)

# Tests Ran
|Box Running Test|Test Description|Commands Ran|
|------------- |------------- |------------- |
|Host Computer|Visit AWS Instance of Wordpress using the HTTPS protocol|https://ec2-3-88-28-219.compute-1.amazonaws.com|
|Host Computer|Log In to WordPress Using the Discord OAuth Connection|-|
|Host Computer|Find Client ID for Discord when choosing to Log In with it|Look at Network Developer Tools|

## Demo
https://drive.google.com/file/d/1IzyT_nw2Y8MwbK8Q1d2wJesQAAsVfN-F/view

# Issues Faced
No Problems were faced in this lab, for one of the few times throughout my Champlain DevOPS experience, everything went without a hitch.