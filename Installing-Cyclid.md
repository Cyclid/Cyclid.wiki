# Prerequisites

* A machine running Linux. Cyclid has been developed to run on Ubuntu 14.04, but other distributions and versions should work just as well.
* Ruby 2.x. Cyclid has been developed against Ruby 2.3 but any 2.x version should work. If you use Ubuntu you might want to to consider installing Ruby 2.3 from the [Brightbox RubyNG PPA](https://www.brightbox.com/docs/ruby/ubuntu/).
* A SQL database. Cyclid uses ActiveRecord, so in theory any database that is supported by ActiveRecord should work. I use MySQL so these instructions will focus on that.

# Dependencies

Cyclid itself has some dependencies. Some it can install & configure itself, some will require you to install & configure them.

* [Sidekiq](http://sidekiq.org/)
* Redis server
* [Mist](https://github.com/Liqwyd/Mist)

## Sidekiq & Redis

Sidekiq is used to run jobs in the background, and in turn depends on Redis to queue data. Cyclid does not use Redis directly.

## Mist

Mist is a simple container & virtual machine scheduler. The Mist Builder plugin for Cyclid uses a Mist server to create LXC containers or GCE virtual machine instances on its behalf.

Other (future) plugins will not require Mist.

## Application server

You'll probably want to run Cyclid behind a reverse proxy, through an application server. These instructions cover installing & configuring Cyclid under Nginx & [Unicorn](https://unicorn.bogomips.org/).

# Process

These instructions assume you are installing Cyclid on an Ubuntu 14.04 machine, with the Brightbox RubyNG PPA enabled.

1.  Install the dependencies for installing the Gems that Cyclid requires:

        $ sudo apt-get install ruby2.3 ruby2.3-dev build-essential cmake mysql-client libmysqlclient-dev redis-server
2.  Install Cyclid:

        $ sudo gem install cyclid -s http://rubygems.cyclid.io

    Rubygems will install the Ruby dependencies for Cyclid automatically, which may include building native extensions for certain Gems.
3.  Create the configuration file:

        $ sudo mkdir /etc/cyclid
        $ sudo vim /etc/cyclid/config

    The configuration file specifies the database connection and a few configuration options to use:

        database: mysql://<username>:<password>@<server>/cyclid
        log: stderr
        dispatcher: local
        builder: mist

    Replace the MySQL username, password & hostname with ones suitable for your database server. The user should have create & update privileges. The database name used here is 'cyclid', but can be any name. The database should already exist on the server (I.e. `create database cyclid;` should already have been run).
4.  Create the Cyclid database:

    **Note**: Need to actually add the `db/init.rb` & `db/schema.rb` into the Gem and give them a suitable name!

        $ cyclid-db-init

    The database schema will be populated and the initial Admin user & organization will be created. The initialization process will create a random password & HMAC secret for the Admin user and print them out at the end E.g.

        Admin secret: fe150f3939ed0419f32f8079482380f5cc54885a381904c15d861e8dc5989286
        Admin password: 9u%Y5ySl

    *Make a note of the secret & password* as you will require them to connect to Cyclid!