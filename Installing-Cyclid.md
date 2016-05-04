These instructions cover installing & configuring your own Cyclid server. If you don't want to go through the trouble of doing that, you might want to [try out the Cyclid Vagrant instance](http://cyclid.io/2016/05/04/cyclid-vagrant-box-now-available/) instead.

# Prerequisites

* A machine running Linux. Cyclid has been developed to run on Ubuntu 14.04, but other distributions and versions should work just as well.
* Ruby 2.x. Cyclid has been developed against Ruby 2.3 but any 2.x version should work. If you use Ubuntu you might want to to consider installing Ruby 2.3 from the [Brightbox RubyNG PPA](https://www.brightbox.com/docs/ruby/ubuntu/).
* A SQL database. Cyclid uses ActiveRecord, so in theory any database that is supported by ActiveRecord should work. I use MySQL so these instructions reflect that. You'll need a new (empty) database and a user which has create & update permissions.

# Dependencies

Cyclid itself has some dependencies. Some it can install & configure itself, some will require you to install & configure them.

* [Sidekiq](http://sidekiq.org/)
* Redis server
* [Mist](https://github.com/Liqwyd/Mist)

## Sidekiq & Redis

Sidekiq is used to run jobs in the background, and in turn depends on Redis to queue data. Cyclid does not use Redis directly.

## Mist

Mist is a simple container & virtual machine scheduler which is used to create build hosts for use by Cyclid. Cyclid is a client, and you'll need to install & configure the Mist server separately (although if you like, you can run the Mist server on the same machine as Cyclid).

Follow the instructions for [installing Mist](https://github.com/Liqwyd/Mist/wiki/Installing-Mist).

## Application server

You'll probably want to run Cyclid behind a reverse proxy, through an application server. These instructions show how to install & configure [Unicorn](https://unicorn.bogomips.org/) and Nginx with Cyclid.

# Process

These instructions assume you are installing Cyclid on an Ubuntu 14.04 machine, with the Brightbox RubyNG PPA enabled.

1.  Install the dependencies for installing the Gems that Cyclid requires:

        $ sudo apt-get install ruby2.3 ruby2.3-dev build-essential cmake mysql-client libmysqlclient-dev redis-server
        $ sudo mkdir -p /var/lib/cyclid /var/run/cyclid
2.  Install Cyclid:

        $ sudo gem install cyclid -s http://rubygems.cyclid.io

    Rubygems will install the Ruby dependencies for Cyclid automatically, which may include building native extensions for some Gems.
3.  Create the Cyclid configuration file:

        $ sudo mkdir /etc/cyclid
        $ sudo vim /etc/cyclid/config

    The configuration file specifies the database connection and a few configuration options to use:

        database: mysql://<username>:<password>@<server>/<database>
        log: stderr
        dispatcher: local
        builder: mist

    Replace the MySQL username, password & hostname with ones suitable for your database server. The user should have create & update privileges. The database should already exist on the server (I.e. `create database <database>;` should already have been run).
4.  Create the Cyclid database:

        $ cyclid-db-init

    The database schema will be populated and the initial Admin user & organization will be created. The initialization process will create a random password & HMAC secret for the Admin user and print them out at the end E.g.

        Admin secret: fe150f3939ed0419f32f8079482380f5cc54885a381904c15d861e8dc5989286
        Admin password: 9u%Y5ySl

    **Make a note of the secret & password** as you will require them to log in to Cyclid!
5.  Create a file that Sidekiq can use to run Cyclid background jobs:

        $ echo "require 'cyclid'" | sudo tee /var/lib/cyclid/sidekiq.rb

    Now start Sidekiq:

        $ sudo sidekiq -e production -d -P /var/run/cyclid/sidekiq.pid -L /var/log/sidekiq.log -r /var/lib/cyclid/sidekiq.rb

## Installing & configuring Cyclid under Unicorn & Nginx

Cyclid is a Ruby Sinatra application and can be run under any Rack application server. The following instructions cover configuring Cyclid to run with the Unicorn application server with Nginx as a reverse proxy.

1.  Install Unicorn & Nginx:

        $ sudo apt-get install nginx
        $ sudo gem install unicorn

2.  Create a Rack configuration file for Unicorn:

        $ sudo vim /var/lib/cyclid/config.ru

    This is a standard Rack configuration file. The most basic configuration for Cyclid is:

        require 'sinatra'
        require 'cyclid'

        run Cyclid::API::App

3.  Create the Unicorn configuration file:

        $ sudo vim /var/lib/cyclid/unicorn.rb

        working_directory "/var/lib/cyclid"
        pid "/var/run/unicorn.pid"

        stderr_path "/var/log/unicorn.log"
        stdout_path "/var/log/unicorn.log"

        listen "/var/run/unicorn.cyclid.sock"

        worker_processes 4
        timeout 10

4.  Start Unicorn:

        $ sudo unicorn -D -E production -c /var/lib/cyclid/unicorn.rb

5.  Configure Nginx to act as a reverse proxy to Unicorn:

        $ sudo vim /etc/nginx/sites-available/cyclid

        upstream app {
          server unix:/var/run/unicorn.cyclid.sock fail_timeout=0;
        }

        server {
          listen 80;
          server_name cyclid.example.com;
          root /var/lib/cyclid;
          try_files $uri @app;

          location @app {
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            proxy_redirect off;
            proxy_pass http://app;
          }

          error_page 500 502 503 504 /500.html;
          client_max_body_size 4G;
          keepalive_timeout 10;
        }

6.  Enable the Nginx configuration & restart Nginx:

        $ sudo rm /etc/nginx/sites-enabled/default
        $ sudo ln -s /etc/nginx/sites-available/cyclid /etc/nginx/sites-enabled/cyclid
        $ sudo service nginx restart

You should now be able to configure your client to connect to the server, using the admin password & secret that were provided when you created the database.

# Notes

You may want to run Sidekiq & Unicorn under a process supervisor, rather than starting them directly as daemons. I prefer [Runit](http://smarden.org/runit/) for this but any process supervisor or init scheme should work.