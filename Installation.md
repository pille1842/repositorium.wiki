This page details installation instructions for Repositorium.

## Prerequisites

Repositorium has been tested on [Arch Linux](http://www.archlinux.org/) and [Debian Jessie](http://www.debian.org/).
While Windows or Mac OS might work, you're on your own on those operating systems.

Repositorium is based on the [Slim PHP framework](http://www.slimframework.com/). This means that you will need
at least PHP 5.5 on your machine.

You will also need [Composer](http://getcomposer.org/) to install the project's dependencies.

Make sure that [Git](http://git-scm.com/) and [Ack](http://beyondgrep.com/) are available on your machine. If for
any reason you don't want to use Git for your wiki (thus losing any and all file history features), you could
configure Repositorium to use the "Plain File Backend", but I wouldn't recommend it.

## Downloading the project

Clone the repository or download the latest release from the GitHub project page. The `master` branch always contains
the latest release, with actual development being done on the `devel` branch.

If you downloaded the project as a ZIP archive, extract it to any location on your computer. If you wish to use
a webserver like Apache to host your wiki, make sure that the document root points to the `src/public/` directory.

## Install dependencies

Open a terminal in the `src/` folder in the project. Run `composer install` to pull down the project's dependencies.

## Create some directories

You will need three more directories in the `src/` folder that don't come with the release:

* a `storage/` directory that will contain your wiki's content. This also needs to be a Git repository. You can clone
  any existing repository, or just initialize a new one by running `git init storage` in the `src/` folder. If you
  want to use Apache, make sure that the server user owns all the files in the Git repository, or at least has write
  permissions on them.
* a `cache/` directory that Repositorium will use to store compiled template files. Make sure that the webserver user
  has full write access to this directory.
* a `logs/` directory that will contain log files. Make sure that the webserver has full access to this directory.

While the `cache/` and `logs/` directories are hard-coded into Repositorium, you can change the location of your
storage repository in the `src/configuration.php` file. The default path is relative to the `src/public/` directory,
but a full path like `/home/foo/bar` will also work (as long as your webserver can access that directory).

## Configure Repositorium

Open the `src/configuration.php` file and change the settings to your liking. Make particularly sure that the paths
to Git and ack are correct.

## Run it!

Navigate to the `src/public/` directory, open a terminal and run:

```
$ php -S localhost:8000 routing.php
```

Your wiki will run on http://localhost:8000/. If any errors occur or you can't see anything, check the `src/logs/repositorium.log` file to see if something went wrong.

If you want to use Apache, make sure that the `src/public/.htaccess` file can override default settings and that
the rewrite module is active.
