To streamline the development process we use several utilities to handle most of the tasks that you normally would do from a Web UI on the command line. These tools are common in the Drupal world and you might be familiar with some of these, so skip any that you already have setup on your system.

## Install drush (and Terminus + Pandarus)

[[Please see the utilities tool install page for more details|Utility-tool-setup]]


## Vagrant setup (only if you have Pantheon access)

[[Please see the Vagrant setup page for more details|Vagrant-setup]]

## Pantheon Access

To be granted access to Pantheon from one of the members of the team, you will need to do:

1. Create account - https://dashboard.getpantheon.com/register
2. Email webadmin@nyccamp.org for access, include your pantheon account email and subject “Access to ‘nyccamp2014’ project”.

**Please note, access to Pantheon is not required and is not granted to everyone.**

## Fork the NYC Camp website repository

### ONLY do this if you're not using the vagrant setup.

Visit https://github.com/NYC-Camp/website and click "Fork" to create your own copy of the source code.

If your change is minor you may work in the master branch of your fork. If your change is major, you should make a new branch within your fork.

1. Go to: https://github.com/NYC-Camp/website to create your own copy of the source code.
2. Click the fork button
3. Rename your forked repo: Click Settings (on the right lower side of your forked repo on github) and rename the repo to: nyccamp2014

You will need to clone this repo locally. 

** If you have access to Pantheon:**
Do NOT clone the pantheon repo (or push to the pantheon repo). You will *NOT* need to add remotes for the Pantheon repo thanks to hubdrop.
