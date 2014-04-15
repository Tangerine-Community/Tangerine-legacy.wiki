_This document details the normal procedure used for setting up the server portion of an entire Tangerine system. The process may vary depending on your particular needs and situation._

The Tangerine server is a collection of programs using CouchDB, written in Javascript, Ruby and PHP.

The developers of Tangerine use a Digital Ocean server running Ubuntu 12.10.

Make sure to note in the configuration files pasted below portions that say "# Change this"

## Installation

Install apache, passenger, ruby, sinatra

    sudo apt-get install ruby-dev git apache2 couchdb curl wget ant help2man make gcc zlib1g-dev libssl-dev rake help2man rubygems libcurl4-openssl-dev ruby1.8-dev  apache2-prefork-dev libapr1-dev libaprutil1-dev
    sudo gem install passenger sinatra sinatra-cross_origin rest-client

Create apache passenger module

    sudo passenger-install-apache2-module

In `/etc/apache2/mods-available/passenger.load`
    
    LoadModule passenger_module /var/lib/gems/x.x.x/gems/passenger-x.x.x/ext/apache2/mod_passenger.so
    
In `/etc/apache2/mods-available/passenger.conf`

    PassengerRoot /var/lib/gems/x.x.x/gems/passenger-x.x.x
    PassengerRuby /usr/bin/rubyx.x.x`

In `/etc/apache2/mods-available/deflate.conf`

    <IfModule mod_deflate.c>
    
          AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/csv
          AddOutputFilterByType DEFLATE application/x-javascript application/javascript application/ecmascript
          AddOutputFilterByType DEFLATE application/json
          AddOutputFilterByType DEFLATE application/rss+xml

	</IfModule>


In `/etc/apache2/sites-available/tree`

    <VirtualHost *:80>
        ServerName tree.tangerinecentral.org # Change this
        DocumentRoot /var/www/tree/public
        <Directory /var/www/tree/public>
            Allow from all
            Options -MultiViews
        </Directory>
    </VirtualHost>

In `/etc/apache2/sites-available/robbert`

    <VirtualHost *:80>
        ServerName robbert.tangerinecentral.org # Change this
        DocumentRoot /var/www/robbert
        <Directory /var/www/robbert>
            Allow from all
        </Directory>
    </VirtualHost>

In `/etc/apache2/sites-available/tangerine`
	
	<VirtualHost *:80> 
	
	  ServerName databases.tangerinecentral.org # Change this
	  ServerAdmin webmaster@tangerinecentral.org # Change this
	
	  DocumentRoot "/var/www/databases"
	
	  AllowEncodedSlashes On
	  ProxyRequests Off
	  KeepAlive Off
	
	  Alias /robots.txt /var/www/static/robots.txt 
	  
	  ProxyPass /robots.txt !
	  ProxyPass / http://localhost:5984/ nocanon
	  ProxyPassReverse / http://localhost:5984/
	 
	  <Proxy *>
	    Allow from all
	  </Proxy>  
	
	  ErrorLog "/var/log/apache2/couchdb-error"
	  CustomLog "/var/log/apache2/couchdb-access" common
	
	</VirtualHost>

---

#### Security note

Make sure `sites-available/default` isn't letting people see indexes of your directories by adding this option for every `Options` under every `<Directory>` … "directive".

	Options -Indexes

---

Setup your standard robots.txt file in `/var/www/static/robots.txt`
	
	User-agent: *
	Disallow: /

Setup the tree

    cd /var/www
    sudo git clone https://github.com/Tangerine-Community/tree.git
    cd tree/
    sudo mkdir public
    sudo mkdir tmp
    sudo touch tree.log
    sudo chmod 777 tree.log
    sudo cp Config.sample.rb Config.rb
    sudo vim Config.rb
    
Setup robbert

    cd /var/www
    sudo git clone git://github.com/Tangerine-Community/robbert.git
    sudo cp Config.sample.php Config.php
    sudo vim Config.php

Enable all mods

    sudo ae2enmod proxy proxy_http passenger deflate

Enable all sites

	sudo ae2ensite tangerine tree robbert

Restart Apache

    sudo service apache2 restart

At this point you will edit your local copy of _docs/configuration to match the addresses of your server and subdomains.

The last step is to `couchapp push` to `yourserver.com/tangerine` and visit `yourserver.com/tangerine/_design/ojai/index.html`

## Coming soon

_Or not, depending on what we refactor._

ghost login and csv machine

## Troubleshooting

Make sure you haven't run out of memory on a Digital Ocean server by creating a swapfile. [Digital Ocean guide](https://www.digitalocean.com/community/articles/how-to-add-swap-on-ubuntu-12-04)

Error messages about qualified host names.

Insert this in `etc/apache2/apache2.conf`

    # get rid of annoying warning about qualified host names
    ServerName localhost
