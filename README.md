### For first use, maybe you need to think updating your server’s package index

~~~
sudo apt update
~~~

### Now let’s install Nginx

~~~
sudo apt install nginx
~~~

### To install php ENV

~~~
sudo apt install -y php php-curl libapache2-mod-php php-mbstring php-xmlrpc php-soap php-gd php-xml php-cli php-zip php-bcmath php-tokenizer php-json php-pear php8.3-mysql
~~~

### Install Laravel required packages
~~~
sudo apt install php-mbstring php-xml php-bcmath php-curl
~~~

### Install MySQL
~~~
sudo apt install mysql-server
~~~


### To install composer

~~~
curl -sS https://getcomposer.org/installer | php 
sudo mv composer.phar /usr/local/bin/composer 
~~~

~~~
cd /var/www/html
~~~

### To create project

~~~
sudo composer create-project laravel/laravel learn-vm
~~~

~~~
cd <your_project_name_here>
~~~

~~~
sudo chown www-data:www-data * -R
sudo chown www-data:www-data .* -R
~~~

### To instal nodejs & npm
~~~
cd learn-vm
sudo npm install
~~~

### to create nginx configuration file
~~~
sudo nano /etc/nginx/sites-available/learn-vm

server {
    listen 80;
    server_name vm ip;

    root /var/www/html/learn-vm/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}
~~~

### To activate the new virtual host configuration file, create a symbolic link to your_repo in sites-enabled

~~~
sudo ln -s /etc/nginx/sites-available/learn-vm /etc/nginx/sites-enabled/
~~~

### To confirm that the configuration doesn’t contain any syntax errors, you can use

~~~
sudo nginx -t
~~~

### To apply the changes, reload Nginx with
~~~
sudo systemctl reload nginx
~~~

### To create mysql database

~~~
sudo mysql

CREAYE DATABASE learnvm;

CREATE USER 'learnuser'@'localhost' IDENTIFIED BY 'F419386Yf=***';

GRANT ALL PRIVILEGES ON learnvm.* TO 'learnuser'@'localhost';

exit
~~~

### Change to new database in env file 

### To run databases
```
sudo php artisan migrate
sudo php artisn config:clear
```

~~~ To view your application after deployment, open your VM's public IP address in your browser.

Note: If the application doesn't load, make sure that HTTP (port 80) or HTTPS (port 443) is enabled in your VM's network security rules.

Go to your cloud provider's VM settings and allow inbound traffic on port 80 (HTTP) or port 443 (HTTPS).
~~~

