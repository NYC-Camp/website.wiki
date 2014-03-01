### Background (Why Vagrant?)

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

See: [Hashimoto, Mitchell (2013-05-30). Vagrant: Up and Running (Kindle Locations 194-209). O'Reilly Media. Kindle Edition.](http://www.amazon.com/Vagrant-Up-Running-Mitchell-Hashimoto/dp/1449335837)

### Vagrant using Kalastack

In order to standardize our development environments across our team we will be utilizing [Kalastack](https://github.com/kalamuna/kalastack) by [Kalamuna](http://www.kalamuna.com/). Kalastack is a preconfigured LEMP stack for Drupal development that leverages Vagrant (see above) and [Puppet](http://puppetlabs.com/). Kalastack was engineered to work seamlessly with [Pantheon](https://www.getpantheon.com/). 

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

If the virtual machine has been destroyed with `vagrant destroy`, it will need to download all of the package data again (just like the first run of `vagrant up`.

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


### 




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
* More useful Terminatur commands can be found [here](https://github.com/kalamuna/terminatur#some-more-indepth-things).
