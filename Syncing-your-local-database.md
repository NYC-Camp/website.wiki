From time to time, you will probably need to sync up your local database with the live database. It is important to sanitize the DB when syncing to avoid grabbing real email addresses and passwords of users.

### Updating your local database if you do **NOT** have access to Pantheon

@TODO
If you do not have access to Pantheon, you can grab a sanitized backup of the database by....

### Updating your local database if you **DO** have access to Pantheon

There’s an easy way to do this for those using the vagrant (Kalastack) setup or a non-vagrant setup.

To start, you will need to have the following:

* Terminus
* Pandarus 
* Pantheon drush aliases
* drush (preferably setup using git because you may need to switch branches)

Terminus is used to authenticate using your Pantheon dashboard email and password to gain access to the db dumps.

Pandarus provides the `pan-sql-sync` (with the `--sanitize flag` ← this is very important!!!)

For more information on how to set these tools up, please see the [[Utility-tool-setup page|Utility-tool-setup]].

To sync up a freshly sanitized db, run the following in the docroot of your nyccamp site:

**Step 0 For kalastack users:**

    vagrant ssh

Make sure you’re in your root directory (/var/www/nyccamp2014)

**Step 1:** Authenticate with Pantheon: 

    drush pauth

Enter in your Pantheon dashboard password (and email if prompted for it)

**Step 2:** Update your local db with the sanitized version of the production db

    drush -y pan-sql-sync --sanitize @pantheon.nyccamp2014.live @self

### Troubleshooting

> If you have multiple Pantheon accounts (for example, you have a work account and a separate account for nyccamp)

When doing drush pauth, you might be repeatedly prompted for the password for the undesired email. It won’t matter if you logout. This is because there is a cache file for your email -- see:  .drush/cache/pantheon-persist/terminus-last-email.cache

> mysqldump: Can't create/write to file /srv/bindlings/xxxxx/tmp/pantheon.sql

This is most likely an issue with the version of drush. Try checking out the remotes/origin/6.x drush branch:

To view all of the branches for drush:

    git branch -a
    git checkout remotes/origin/6.x

> Can’t connect to MYSQL server on dbserver.live.xxxxxx

There might be a problem with your drush pantheon aliases. Double check that you have the latest version of the aliases → Download your aliases from your Pantheon dashboard.

> Drush needs to download a library from http://download.pear.php.net/package/Console_Table-1 
	
To properly install this library, the easiest way is to do: `sudo drush --version`. You need to use `sudo` because what happened is that drush tried to download this dependency but was unable to due to permissions.