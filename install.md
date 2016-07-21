#Configuration requise
- Système: Debian 8.0 64 bits ou supérieure
- CPU: 2,4 GHz Dual-Core
- Mémoire vive: 4Go de RAM
- Disque dur: 20Go d'espace libre
- Serveur: SMTP
- Apache version 2.4 ou supérieure
- PHP version 5.6 ou supérieure
- MySQL version 5 ou supérieure
- MongoDB version 3.0 ou supérieure

#Installation (linux/debian)
_<h2>1. Installation Apache webserver, PHP5, Mysql</h2>_


    root@debian# apt-get install apache2
    root@debian# add-apt-repository ppa:ondrej/php5-5.6
    root@debian# apt-get update
    root@debian# upgrade
    root@debian# apt-get install php5
    root@debian# php5-common mysql-server libapache2-mod-php5 php5-mysql php5-curl php-apc

_<h2>2. Ajouter "ServerName localhost" dans le fichier de configuration d'Apache</h2>_


    root@debian# echo "ServerName localhost" >>/etc/apache2/apache2.conf

_<h2>3. Redémarrer le serveur Apache</h2>_


    root@debian# service apache stop
    root@debian# service apache2 start

*ou en une seule ligne : service apache2 restart*

_<h2>4. Installation de Git</h2>_


    root@debian# apt-get install git

_<h2>5. Installation de MongoDB 3.x.x (dernière version disponible)</h2>_


    root@debian# apt-key adv --keyserver keyserver.ubuntu.com --recv 7F0CEB10
    root@debian# echo "deb http://repo.mongodb.org/apt/debian wheezy/mongodb-org/3.0 main" | tee /etc/apt/sources.list.d/mongodb-org-3.0.list
    root@debian# apt-get update
    root@debian# apt-get install -y mongodb-org

_<h2>6. Extension PHP(PHP-Pear, PHP-Dev) pour le support de MongoDB</h2>_


    root@debian# apt-get update
    root@debian# apt-get upgrade
    root@debian# apt-get install php-pear php5-cli php5-dev
    root@debian# pecl install mongo
    root@debian# pecl install mongodb

*Ajouter l'extension "Mongo" dans le fichier de configuration pour l'interpréteur PHP en ligne de commande:*


    root@debian# echo "extension=mongo.so" >> /etc/php5/cli/php.ini

*Ajouter l'extension "Mongo" dans le fichier configuration du PHP sous forme de module Apache:*


    root@debian# echo "extension=mongo.so" >> /etc/php5/apache2/php.ini

_<h2>7. Télécharger et installer CBSDPlatform</h2>_

*Se mettre dans le répertoire de serveur web:*


    root@debian# cd /var/www/html/

*Récupérer le projet existant sur GitHub:*


    root@debian# git clone https://github.com/Biobanques/cbsd_platform.git

_<h2>8. Configurer l'application</h2>_

Pour que tout fonctionne correctement,le serveur web doit avoir accès en écriture sur les répertoires suivants :
  *  /protected/runtime
  *  /assets

Créer le CommonProperties.php:


    root@debian# cp /var/www/html/cbsd_platform/webapp/protected/components/CommonProperties_default.php /var/www/html/cbsd_platform/webapp/protected/components/CommonProperties.php

Ouvrir le nouveau fichier avec un éditeur de texte, et suivre les instructions pour remplir le fichier de configuration avec vos informations.

_<h2>9. Configurer le cron tasks</h2>_

- Pour envoyer un email:

Ajoutez le cron tasks pour envoyer un email. Par exemple tous les 5 minutes, sous environnement Unix , tapez crontab -e dans la console et ajoutez:

*/5 * * * * /var/www/html/cbsd_platform/webapp/protected/yiic sendmail

- Pour importer les items provenant de la base FileMaker (disponible seulement si les fichiers sont présents dans le dossier d'import):

Ajoutez le cron tasks pour importer les items provenant de la base FileMaker. Par exemple tous les 5 minutes, sous environnement Unix , tapez crontab -e dans la console et ajoutez:

*/5 * * * * /var/www/html/cbsd_platform/webapp/protected/yiic importneuropathanonyme (fichiers anonymes)

*/5 * * * * /var/www/html/cbsd_platform/webapp/protected/yiic importneuropathnominatif (fichiers nominatifs)

NB: Les fichiers de la base FileMaker doivent être placé dans le dossier "files/anonyme" pour les données anonymes, et dans le dossier "files/nominatif" pour les données nominatifs (ces chemins sont définis par défaut dans le CommonProperties.php).
Il faudra alors créer les dossiers suivants:


    root@debian# mkdir /var/www/html/cbsd_platform/webapp/protected/files
    root@debian# mkdir /var/www/html/cbsd_platform/webapp/protected/files/anonyme
    root@debian# mkdir /var/www/html/cbsd_platform/webapp/protected/files/anonyme/not_imported
    root@debian# mkdir /var/www/html/cbsd_platform/webapp/protected/files/anonyme/treated
    root@debian# mkdir /var/www/html/cbsd_platform/webapp/protected/files/nominatif
    root@debian# mkdir /var/www/html/cbsd_platform/webapp/protected/files/nominatif/not_imported
    root@debian# mkdir /var/www/html/cbsd_platform/webapp/protected/files/nominatif/saved
    root@debian# mkdir /var/www/html/cbsd_platform/webapp/protected/files/nominatif/treated

La commande va scanner dans le dossier défini et importer le contenu des fichiers xml détecté.

Les fichiers importés seront sauvegardé dans un sous-dossier appelé "treated", les données qui n'ont pas pu être importé seront sauvegardé dans un sous-dossier appelé "not_imported" sous forme d'un fichier texte.

_<h2>9. Installer PHPMyAdmin (pour le module SIP)</h2>_


    root@debian# apt-get install phpmyadmin
    root@debian# sudo ln -s /usr/share/phpmyadmin/ /var/www/html/phpmyadmin
    