### Background: Excerpt from the book "Vagrant: Up and Running" by Mitchell Hashimoto.

#### Why Vagrant?

In order to understand the need for a tool like Vagrant, it is important to understand the old ways that Vagrant is trying to replace. Prior to Vagrant, the preferred method of working on a web application was to install and configure all the software you needed (e.g., Apache, MySQL, RabbitMQ, etc.) locally on your development machine. 

I admit that in the days when web applications were almost certainly just PHP and MySQL alone, this made a lot of sense. Once installed, both technologies are generally “set and forget” and they just work. They also work well with multiple projects due to easy virtual hosts in Apache and database isolation with MySQL. 

But today, modern web applications have a lot more moving parts, a lot more options for underlying technologies, and a lot more overall complexity. While PHP and MySQL are still very popular, they no longer clearly dominate the market, and languages like JavaScript, Python, and Ruby are quickly becoming the dynamic languages of choice. For databases, there are now a handful of choices that are equally correct in their valid use case (e.g., MySQL, PostgreSQL, Redis, Riak, Cassandra, etc.). 

In addition to just languages and databases, there are multiple web servers, application servers, and backend services each with their own use cases (e.g., Apache, Nginx, Unicorn, Thin, RabbitMQ, Solr, etc.). 

The various combinations of these technologies that may be used quickly becomes out of hand, and keeping everything properly configured and installed locally is a nightmare. There are other issues with the local install practice as well: 

* Everything must be installed manually, by a human. Installing some of the aforementioned software is not at all trivial, especially on Mac OS X and Windows, the primary development platforms. A lot of the software doesn’t even compile or run on Windows at all! 
* Configuration is even more difficult than installation. Once the software is installed, it has to be configured. Developers are unlikely to know how to configure it to best resemble production. Misconfigured software can lead to functionality that appears to work in development, but doesn’t work the same in production. 
* **With manually set up development environments, there is a stark difference between development and production. This leads to a lot of “works on my machine” bugs (i.e., bugs that don’t appear on a developer’s machine, but appear in production). Ideally, development would mirror production identically.**
* Multiple projects are difficult to impossible, because each project usually requires slightly different configurations of their services, or can require completely different backend systems. The result is either a brittle setup of poorly configured dependencies, or a system that is running a lot of services that each individual web application may not need. It all gets messy very quickly. 
* It’s difficult to keep development environments in sync with other team members, or to bring a new team member on board. Because each developer is responsible for a separate development environment, it is easy for the environments to quickly get out of sync. And when new team members are hired, they are personally responsible for manually setting up an entire complex development environment. The result is confusion and long on-boarding times before new team members can actually start working on the project itself. 
* It’s difficult for multiple developers to use different operating systems. Some server software is very difficult or impossible to run on certain operating systems. Therefore, developers are stuck mostly using the operating system that is best documented for setting up their development environment.

Vagrant is a modern solution to all of these problems. While not strictly required, Vagrant encourages automation to set up your development environments using shell scripts or configuration management software. Vagrant allows you to work with the same operating system that is running in production, whether your physical development machine is running Linux, Mac OS X, or Windows. Because Vagrant puts your development environment into a virtual machine, working with multiple projects is easy, because each project just get its own virtual machine. Finally, working with a team is easier than ever, since you can share the virtual machine image. And bringing a new team member on board is as simple as telling them to build their Vagrant machine with a single command.

#### See: [Hashimoto, Mitchell (2013-05-30). Vagrant: Up and Running (Kindle Locations 194-209). O'Reilly Media. Kindle Edition.](http://www.amazon.com/Vagrant-Up-Running-Mitchell-Hashimoto/dp/1449335837)

## Vagrant using Kalastack

In order to standardize our development environments across our team we will be utilizing [Kalastack](https://github.com/kalamuna/kalastack) by [Kalamuna](http://www.kalamuna.com/). Kalastack is a preconfigured LEMP stack for Drupal development that leverages Vagrant (see above) and [Puppet](http://puppetlabs.com/). Kalastack was engineered to work seamlessly with [Pantheon](https://www.getpantheon.com/).

Kalastack uses NFS file sharing. You can access your server webroot at ~/kalabox/www on your host machine (if you cloned Kalastack in your home directory). This way you can use your local IDE to edit files on your server.

## Setup Kalastack

**Step 1:** Install Vagrant (you are going to need at least version 1.3.5)

Follow the steps outlined on: http://www.vagrantup.com/downloads.html

**Step 2:** Install VirtualBox (you are going to need at least version 4.2.18)

Follow the steps outlined on: https://www.virtualbox.org/wiki/Downloads

**Step 3:** Clone Kalastack (*important:* don’t download from the website, use git clone)  

Clone the kalastack repo into a directory of your choosing (your home directory is fine, you don’t need to place it in the same directory as the root for your websites).
 
    git clone git://github.com/kalamuna/kalastack.git
    cd kalastack

**Step 4:** Recompile the vagrant plugin

    vagrant plugin install vagrant-hostsupdater

**Step 5:** Start up your virtual machine 

    vagrant up

During this process, you will be prompted for your admin password (password for your computer). This process takes a good bit of time the very first time you `vagrant up` because a packaged box containing a virtual machine is downloaded to your local machine and cached for future use.

After this box is downloaded, it begins to boot as a sandboxed virtual machine using VirtualBox. Once booted, it runs the provisioning script included with kalastack. This initiates the download and installation of packages on the new virtual machine.

The time for all of this to happen depends a lot on the speed of your Internet connection.

On future runs of `vagrant up`, the packaged box will be cached on your local machine and Vagrant will only need to boot the virtual OS, which should happen in about 30 seconds.

If the virtual machine has been destroyed with `vagrant destroy`, it will need to download all of the package data again (just like the first run of `vagrant up`). Please keep in mind that destroying your box will destroy the ssh keys you have created inside your box (and presumably added to Pantheon) as well as any other customization you may have made such as adding zsh or aliases. 

To re-run the provisioning script at any point in the future, use `vagrant provision`. This will update all the software but likely not need to download anything large. You should try to run this periodically to ensure all your software is up-to-date.

### Troubleshooting Kalastack

If you run into any problems with these steps, try:

    vagrant provision

In case vagrant provision doesn’t work, try to halt your vagrant machine and provision it with the `--provision` flag:

    vagrant halt
    vagrant up --provision

If you really can’t move forward, try:

    vagrant destroy
    vagrant up

**Windows 7 Troubleshooting tips:**

> `vagrant up` command failed with error “Vagrantfile:55:in `>': comparison of String with 12288 failed (ArgumentError)”. 

This has been fixed in Vagrantfile and merged into the kalastack 3.x branch (the current default).

> `vagrant up` command fails with error “HostsUpdater.rb:82:in `initialize': Permission denied - C:/Windows/system32/drivers/etc/hosts (Errno::EACCES)”. 

After manually giving “Full control” permissions to all users, the command ran to completion. However, leaving the permissions like this might be a security hole for malware, so you might want to change them back to “Read; Read & Execute” only for all users.

### Basic Vagrant Commands

To shutdown your machine run:

    vagrant halt

To start up your machine, navigate to your kalastack directory (where the Vagrantfile exists) and run:

    vagrant up  

If you’re machine is already up and you would like to restart it run:

    vagrant reload

If you would like to suspend your machine and save it at an exact “point-in-time state” run:
    vagrant suspend

If your machine is suspended and you would like to resume run:

    vagrant resume

* More useful Vagrant commands can be found [here](http://docs.vagrantup.com/v2/cli/index.html).

### Terminus/Terminatur

Kalastack includes [Terminatur](https://github.com/kalamuna/terminatur) which extends Pantheon’s kick ass Drush extension [Terminus](https://github.com/pantheon-systems/terminus). You will use some of the Terminatur commands to setup your site locally.

* More useful Terminatur commands can be found [here](https://github.com/kalamuna/terminatur#some-more-indepth-things).

### Setting up your local site

*Step 1:* ssh into your virtual machine (remember to `cd kalastack` if you are not already there)

    vagrant ssh

**Step 2:** Get your Pantheon connection setup

Authenticate with Pantheon and pull down your drush aliases. From within your vagrant box:
    drush ta

and Enter your email and Pantheon (dashboard) password.

If you receive a message that drush is not installed, please DO NOT install drush. Something went wrong during the Kalastack installation section above. Please refer to the troubleshooting steps above. Be sure to exit out the box first.

**Step 3:** Clone Repo on Pantheon

Grab a copy of the dev-nyccamp2014.gotpantheon.com instance and bring it down locally:

    drush pullsite nyccamp2014.dev

Choose option 1 - “Get it from the latest Pantheon Backup”

If you are unable to clone and receive an error message like this: “Could not clone code from the remote repository. Check that your SSH key is loaded and the codeserver is reachable.”

The easiest way to deal with this is to just add a new ssh key to your Pantheon dashboard 
(http://helpdesk.getpantheon.com/customer/portal/articles/366938-generating-ssh-keys). This is a [known SSH forwarding issue](https://github.com/kalamuna/kalastack/issues/3). Please keep in mind that destroying your box (`vagrant destroy`) will destroy the ssh keys you have created inside your box (and presumably added to Pantheon) as well as any other customization you may have made such as adding zsh or aliases. 

`pullsite` also does the following: creates hosts entry, vhost, alias and edits settings.php

**Step 4:** Grab a sanitized version of the production database:

Before you run the following command, you will need to setup Pandarus first. Please see the [[Pandarus section|Utility-tool-setup]] for install instructions.

    drush -y pan-sql-sync --sanitize @pantheon.nyccamp2014.live @self

**Step 5:** Fork the NYC Camp website upstream repo on Github

1. Go to: https://github.com/NYC-Camp/website
2. Click the fork button
3. Rename your forked repo: Click Settings (on the right lower side of your forked repo on github) and rename repo nyccamp2014 -- Note: You do not need to clone this repo locally.

**Step 6:** Edit your git remotes

On your host machine (not your virtual machine), you will need to cd to where you cloned kalastack. If you chose your home directory, the path would be: ~/kalabox/www/nyccamp2014.

Note: you should already have this because you used the command drush pullsite.

cd to this location and edit your remotes:

    git remote set-url origin ssh://git@github.com:[YOUR-GitHub-USERNAME]/nyccamp2014.git
    git remote add upstream ssh://git@github.com:NYC-Camp/website.git

**Step 7:** Edit your hosts file on your host computer (not your virtual machine)

Add to /etc/hosts on your host computer: `1.3.3.7 nyccamp2014.kala`

**Step 8:** Celebrate! 

You should now be able to navigate to http://nyccamp2014.kala in your browser! Success!

### Other Tips

Once you’ve logged into your vagrant box (`vagrant ssh`), you can log in to MySQL with

    mysql -u root -ppassword

The word “password” is the password. ;) 

For Sequel Pro users, under the SSH settings, the login info is:

    Name: Kalabox
    MySQL Host: 127.0.0.1
    Username: root
    Password: password
    SSH Host: kala
    SSH User: vagrant
    SSH Key: ~/.vagrant.d/insecure_private_key