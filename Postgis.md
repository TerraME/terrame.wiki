# Tutorial to Install PostGIS

PostGIS is a spatial database extension for PostgreSQL, a Database Management System (DBMS).
TerraME allows working with PostGIS databases easily. This page describes how to install the PostGIS
that is currently used for the automatic tests. Other installations might work but were not tested.

## Mac

If you have another installation of PostgreSQL you can remove it using the steps described [here](http://hzchirs-blog.logdown.com/posts/142678-how-completely-uninstall-postgresql-9x-on-mac-osx).

First you need to install Homebrew. Open a terminal and execute:

```sh
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Still in the terminal, execute the following commands to install PostgreSQL and PostGIS:

```sh
brew install postgresql
mkdir -p ~/Library/LaunchAgents
ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LauchAgents
launchctl load ~/Library/LauchAgents
brew install postgis
```

Add a new user to manage the service to be started. You will be asked for a password.

```sh
createuser -s postgres -P
```

Start PostgreSQL as a service:

```sh
brew services start postgresql
```

## Windows
