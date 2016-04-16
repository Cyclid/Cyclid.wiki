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

1. Install the dependencies for installing the Gems that Cyclid requires:
    ```
    $ sudo apt-get install ruby2.3 ruby2.3-dev build-essential cmake mysql-client libmysqlclient-dev
    ```
2. Install Cyclid:
    ```
    $ sudo gem install cyclid -s http://rubygems.cyclid.io
    ```
    Rubygems will install the Ruby dependencies for Cyclid automatically, which may include building native extensions for certain Gems.