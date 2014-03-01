To streamline the development process we use several utilities to handle most of the tasks that you normally would do from a Web UI on the command line. These tools are common in the Drupal world and you might be familiar with some of these, so skip any that you already have setup on your system.

## Install drush (and Terminus + Pandarus)

### Install drush:

To read more about drush, please see: https://drupal.org/project/drush and http://drush.ws/

Make sure the /usr/share/php folder is available for our drush lib.

    test ! -d /usr/share/php && mkdir -p /usr/share/php

Clone the 6.x branch of drush. 

    git clone --branch=6.x https://github.com/drush-ops/drush.git /usr/share/php/drush

Create a symbolic link to your drush executable.

    test ! -d /usr/local/bin && mkdir -p /usr/local/bin
    ln -s /usr/share/php/drush/drush /usr/local/bin/drush

Confirm that your link is all setup:

    which drush

Confirm drush 6.x is installed

    drush --version


### Install Terminus:

Terminus allows you to do anything you can in the Pantheon dashboard from command line. If you have access to Pantheon, this installation is **REQUIRED**. This is because it allows you to authenticate in order to grab a sanitized database. To read more about Terminus, please see: https://www.getpantheon.com/blog/terminus-pantheon-cli and https://github.com/pantheon-systems/terminus.

### Steps
Make sure we have a ${HOME}/.drush directory

    test ! -d ~/.drush && mkdir ~/.drush

Clone the terminus repository into our ${HOME}/.drush directory

    git clone https://github.com/pantheon-systems/terminus.git ~/.drush/terminus

Clear drush cache so that we can confirm our plugin

    drush cc all

Confirm Terminus is installed for drush

    drush help --filter=terminus

### Install Pandarus

Pandarus gives us the ability to sync your local database with the latest _sanitized_ database. If you have access to Pantheon, this installation is **REQUIRED**. We value the security of our user accounts and we must all be working with a sanitized database locally (See https://github.com/NYC-Camp/website/issues/34 for the discussion). To read more about Pandarus, please see: https://drupal.org/project/Pandarus.

Fetch the pandarus.drush.inc & sync.sql.pan.inc which are required for Pandarus to function

    wget http://j.mp/1fnpbAy -O ~/.drush/pandarus.drush.inc
    wget http://j.mp/NB4ElR -O ~/.drush/sync.sql.pan.inc

Clear drush cache so that we can confirm our pandarus plugin

    drush cc all

Confirm Pandarus is installed for drush

    drush help --filter=pandarus


## Vagrant setup (only if you have Pantheon access)

[[Please see the Vagrant setup page for more details|Vagrant-setup]]