# Deploy Laravel on an Azure Linux VM

This guide walks you through deploying a Laravel application on an Azure Linux Virtual Machine using **Nginx**, **PHP**, **MySQL**, and **Composer**.

---

## 1. Update the Server

Before installing any packages, update your server's package index.

```bash
sudo apt update
sudo apt upgrade -y
```

---

## 2. Install Nginx

```bash
sudo apt install -y nginx
```

---

## 3. Install PHP and Required Extensions

Install PHP along with the extensions required by Laravel.

```bash
sudo apt install -y \
php php-fpm php-cli php-common \
php-curl php-mbstring php-xml php-soap \
php-gd php-bcmath php-zip php-mysql
```

> **Note:** If you're using a specific PHP version (for example PHP 8.4), install the matching packages instead.

---

## 4. Install MySQL

```bash
sudo apt install -y mysql-server
```

---

## 5. Install Composer

```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

composer --version
```

---

## 6. Create a Laravel Project

Move to the web root directory.

```bash
cd /var/www/html
```

Create a new Laravel project.

```bash
sudo composer create-project laravel/laravel learn-vm
```

Move into the project directory.

```bash
cd learn-vm
```

---

## 7. Set File Permissions

Laravel requires write access to the `storage` and `bootstrap/cache` directories.

```bash
sudo chown -R www-data:www-data .
sudo chmod -R 775 storage bootstrap/cache
```

---

## 8. Install Node.js and NPM

Install Node.js and NPM.

```bash
sudo apt install -y nodejs npm
```

Install the project dependencies.

```bash
npm install
```

Build the frontend assets.

```bash
npm run build
```

---

## 9. Configure Nginx

Create a new Nginx configuration file.

```bash
sudo nano /etc/nginx/sites-available/learn-vm
```

Paste the following configuration:

```nginx
server {
    listen 80;
    server_name YOUR_VM_PUBLIC_IP;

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
```

> Replace `YOUR_VM_PUBLIC_IP` with your VM's public IP address.

---

## 10. Enable the Nginx Site

```bash
sudo ln -s /etc/nginx/sites-available/learn-vm /etc/nginx/sites-enabled/
```

---

## 11. Test and Reload Nginx

Check the configuration.

```bash
sudo nginx -t
```

Reload Nginx.

```bash
sudo systemctl reload nginx
```

---

## 12. Create the MySQL Database

Open MySQL.

```bash
sudo mysql
```

Run the following SQL commands.

```sql
CREATE DATABASE learnvm;

CREATE USER 'learnuser'@'localhost'
IDENTIFIED BY 'YOUR_PASSWORD';

GRANT ALL PRIVILEGES
ON learnvm.*
TO 'learnuser'@'localhost';

FLUSH PRIVILEGES;

EXIT;
```

---

## 13. Configure Laravel

Open the `.env` file.

```bash
nano .env
```

Update your database settings.

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=learnvm
DB_USERNAME=learnuser
DB_PASSWORD=YOUR_PASSWORD
```

---

## 14. Generate the Application Key

```bash
php artisan key:generate
```

---

## 15. Run Database Migrations

```bash
php artisan migrate
```

Clear the configuration cache.

```bash
php artisan config:clear
```

---

## 16. Restart Services

```bash
sudo systemctl restart nginx
sudo systemctl restart php8.4-fpm
```

> Replace `php8.4-fpm` with your installed PHP version if necessary.

---

## 17. View Your Application

Open your VM's public IP address in your browser.

```
http://YOUR_VM_PUBLIC_IP
```

---

## Troubleshooting

If your application doesn't load, check the following:

- HTTP (Port **80**) is allowed.
- HTTPS (Port **443**) is allowed (if using SSL).
- Nginx is running.
- PHP-FPM is running.
- Your Nginx configuration is correct.
- Laravel has the correct file permissions.

### Azure

Go to:

**Virtual Machine → Networking → Add Inbound Port Rule**

Allow the following ports:

- HTTP (80)
- HTTPS (443)

After enabling the ports, refresh your browser and your Laravel application should be accessible.
