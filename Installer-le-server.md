# Installation du server KBAES

## LAMP, Laravel

### Installer le serveur LAMP, les dépendances de laravel

```shell
sudo apt-get install apache2 php7.2 php7.2-mysql php7.2-mbstring php7.2-xml mysql-server libapache2-mod-php7.2 unzip
```

### Configurer apache 2 et le vhost

modifier le vhost par défaut `sudo vi /etc/apache2/sites-available/000-default.conf`

```htaccess
<virtualHost *:80>
        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html/public

        <Directory /var/www/html/public>
                Options FollowSymLinks Indexes Multiviews
                AllowOverride All
                Require all granted
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

</VirtualHost>
```

> *__DEV ENV uniquement__: remplacer __www-data__ dans les utilisateurs du envvars apache 2`sudo vi /etc/apache2/envvars`*
> `export APACHE_RUN_USER=vagrant`
> `export APACHE_RUNGROUP=vagrant`

### Installer composer

```shell
curl -L https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
rm composer-setup.php
```

## Mysql

créer un utilisateur et une DB

```mysql
CREATE USER 'kbaes'@'localhost' IDENTFIED BY '000000';
CREATE DATABASE kbaes;
GRANT ALL ON kbaes.* to 'kbaes'@'localhost';
```
## Redis

Pour linux (ubuntu/debian)

Vérifier si redis est à la bonne version (5.0.3) sur les repo de la distro

```shell
apt-cache policy redis
```

Si oui, `sudo apt-get install redis` et sauter l'étape suivante

### Compilation et installation

Installer le nécessaire à la compilation:

```shell
sudo apt-get install build-essential tcl
```

```shell
wget http://download.redis.io/releases/redis-5.0.3.tar.gz
tar xvf redis-5.0.3.tar.gz
cd redis-5.0.3.tar.gz
make
make test
sudo make install
```

### Editer la configuration

Ouvrir `/etc/redis/redis.conf`

> *__note__: Si le fichier n'est pas présent le copier depuis le dossier des sources de redis*

```conf
bind 0.0.0.0

...

# If you run Redis from upstart or systemd, Redis can interact with your
# supervision tree. Options:
#   supervised no      - no supervision interaction
#   supervised upstart - signal upstart by putting Redis into SIGSTOP mode
#   supervised systemd - signal systemd by writing READY=1 to $NOTIFY_SOCKET
#   supervised auto    - detect upstart or systemd method based on
#                        UPSTART_JOB or NOTIFY_SOCKET environment variables
# Note: these supervision methods only signal "process is ready."
#       They do not enable continuous liveness pings back to your supervisor.
supervised systemd

...

# The working directory.
#
# The DB will be written inside this directory, with the filename specified
# above using the 'dbfilename' configuration directive.
#
# The Append Only File will also be created inside this directory.
#
# Note that you must specify a directory here, not a file name.
dir /var/lib/redis
```