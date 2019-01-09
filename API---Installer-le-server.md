- [LAMP, Laravel](#lamp-laravel)
  - [Installer le serveur LAMP, les dépendances de laravel](#installer-le-serveur-lamp-les-d%C3%A9pendances-de-laravel)
  - [Configurer apache 2 et le vhost](#configurer-apache-2-et-le-vhost)
  - [Installer composer](#installer-composer)
- [Mysql](#mysql)
- [Redis](#redis)
  - [Compilation et installation](#compilation-et-installation)
  - [Enregistrer le service](#enregistrer-le-service)
    - [Créer les utilisateur, groupes et répertoires pour Redis](#cr%C3%A9er-les-utilisateur-groupes-et-r%C3%A9pertoires-pour-redis)
  - [Editer la configuration](#editer-la-configuration)
  - [Démarrer et tester le service Redis](#d%C3%A9marrer-et-tester-le-service-redis)
- [Node](#node)
- [Télécharger les sources et les dépendances](#t%C3%A9l%C3%A9charger-les-sources-et-les-d%C3%A9pendances)
  - [Configurer API](#configurer-api)
- [Laravel echo server](#laravel-echo-server)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Inscrire laravel echo server dans supervisor](#inscrire-laravel-echo-server-dans-supervisor)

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
>     `export APACHE_RUN_USER=vagrant`
>     `export APACHE_RUNGROUP=vagrant`

Activer la réécriture d'url

```shell
sudo a2enmod rewrite
```

redémarrer le service apache

```shell
sudo systemctl restart apache2
```
### Installer composer

```shell
curl -L https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
rm composer-setup.php
```

## Mysql

créer un utilisateur et une DB

```mysql
CREATE USER 'kbaes'@'localhost' IDENTIFIED BY '000000';
CREATE DATABASE kbaes;
GRANT ALL ON kbaes.* to 'kbaes'@'localhost';
```
## Redis

Rédigé d'après [ce tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-redis-on-ubuntu-16-04)

Pour linux (ubuntu/debian)

Vérifier si redis est à la bonne version (5.0.3) sur les repo de la distro

```shell
apt-cache policy redis
```

Si oui, `sudo apt-get install redis` et sauter à l'étape __Editer la configuration__

### Compilation et installation

Installer le nécessaire à la compilation:

```shell
sudo apt-get install build-essential tcl
```

```shell
wget http://download.redis.io/releases/redis-5.0.3.tar.gz
tar xvf redis-5.0.3.tar.gz
cd redis-5.0.3
make
make test
sudo make install
```

### Enregistrer le service

Ouvrir ou créer `/etc/systemd/system/redis.service`

```conf
[Unit]
Description=Redis In-Memory Data Store
After=network.target

[Service]
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
ExecStop=/usr/local/bin/redis-cli shutdown
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Créer les utilisateur, groupes et répertoires pour Redis

```shell
sudo adduser --system --group --no-create-home redis
sudo mkdir /var/lib/redis
sudo chown redis:redis /var/lib/redis
sudo chmod 770 /var/lib/redis
```

### Editer la configuration

Copier le fichier de configuration de redis dans etc:

```shell
sudo mkdir /etc/redis
sudo cp redis.conf /etc/redis/
```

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

### Démarrer et tester le service Redis

```shell
sudo systemctl start redis
sudo systemctl status redis
```

Si tout va bien, le service apparait avec *Active: active* indiqué en vert.

Pour le tester, commencer par un ping

```shell
redis-cli PING
# Affiche PONG
```

Créer ensuite une clé et vérifier sa persistance

```shell
redis-cli
> set test "Je suis un test"
# Affiche OK
> get test
# Affiche "Je suis un test"
> exit
sudo systemctl restart redis
redis-cli
> get test
# Affiche "Je suis un test"
```

Activer le démarrage automatique du service

```shell
sudo systemctl enable redis
```

## Node

voir [installation via package manager de nodejs](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions-enterprise-linux-fedora-and-snap-packages)

## Télécharger les sources et les dépendances

Depuis `/var/www/html/`

```shell
git clone git@github.com:keep-babbling-and-everyone-survives/kbaes-api.git
composer install
npm ci
```

### Configurer API

cloner le `.env.example` en un `.env`, ajouter les infos de connexion correspondant à la base Mysql et à Redis

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=kbaes
DB_USERNAME=kbaes
DB_PASSWORD=000000

BROADCAST_DRIVER=redis

QUEUE_DRIVER=redis

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```

Utiliser artisan  pour générer les clés utiles et générer les clients passport

```shell
php artisan key:
php artisan passport:keys
php artisan passport:client
```

## Laravel echo server

Laravel echo server est un paquet node, la suite de l'installation est rédigée d'après [ce tutorial (medium)](https://medium.freecodecamp.org/how-to-use-laravel-with-socket-io-e7c7565cc19d)

### Installation

[installer nodejs](https://github.com/nodesource/distributions/blob/master/README.md)

```shell
sudo npm i -g  laravel-echo-server
```

### Configuration

dans `/var/www/html`

```shell
laravel-echo-server init
```

Utiliser _redis_ comme DB et le port _6001_, je n'ai pas encore regardé pour l'utilisation des clés, dans le doute générer une _client ID/key_.

### Inscrire laravel echo server dans supervisor

Installer supervisor

```shell
sudo apt-get install supervisor
```

Ouvrir ou créer `/etc/supervisor/conf.d/laravel-echo.conf`, le remplir comme suit

```conf
[program:laravel-echo]
directory=/var/www/html
process_name=%(program_name)s_%(process_num)02d
command=laravel-echo-server start
autostart=true
autorestart=true
user=vagrant
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/html/storage/logs/echo.log
```

Créer le fichier de log

```shell
touch /var/www/html/storage/logs/echo.log
```

Démarrer la tâche supervisor

```shell
sudo supervisorctl stop all
sudo supervisorctl reread
sudo supervisorctl reload
```

Vérifier que laravel-echo tourne dans supervisor

```shell
sudo supervisorctl status
```