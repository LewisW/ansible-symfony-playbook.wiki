## Getting up and running with local development

##### Notes:

* This is a working document, it will be updated with latest changes as they're made and new steps included.
* If a step lists `[Inside the vagrant box]` in its step, it's assumed you're within the `/var/www/{$appname}` directory inside the vagrant box (`vagrant ssh`) unless otherwise stated. (where `{$appname}` is the name of the application you're working on)

### Pre-requisites:

* Install [Ansible](http://www.ansible.com/home) (however you wish to install it is fine, [homebrew](http://brew.sh/) is a nice way to install things on OS X though)
* Install [vagrant](https://www.vagrantup.com/) & [virtualbox](https://www.virtualbox.org/)
* Add the following line to your `/etc/hosts` file: `192.168.33.99 {$appname}.dev www.{$appname}.dev` _(note: at the time of writing, ansible / vagrant doesn't update the hosts file on the host machine automatically, but it is possible with ansible or a vagrant plugin)_

### To get vagrant up and running

* Change directory to where you've cloned the repository to.
* Run `./ansible/install-dependencies.sh` to install dependencies that ansible has.
* Run `vagrant up` to bring up the virtual box and provision it using ansible. 
  * If you ever need to re-provision the box, you can run `vagrant provision` if the box is currently running and it'll re-provision it, or `vagrant up --provision` if it's not currently running.
* Run `vagrant ssh` to SSH into the box.

### Running the required services

// TODO 

### Setup the Database

* [Inside the vagrant box] Run `php app/console doctrine:schema:create` to create the database schema

### Testing

To run all behat tests, you'll need selenium installed on your **host** machine (not the vagrant box) and you'll need to be running a selenium server for it to all be handled properly.

To run a selenium server, you'll want to alias the command for this to something more memorable.

For example: if using ZSH - you could add something similar to the following to you `~/.zshrc` file: (Bash users could add it to `.bashrc` or `.bash_profile` depending on what's used)

`alias selenium="java -jar /Users/{$USER}/code/selenium/selenium-server-standalone-2.44.0.jar -Dwebdriver.chrome.driver=/Users/{$USER}/code/selenium/chromedriver"`

Replacing `{$USER}` with your own username, and ensuring the `selenium-server-standalone-2.44.0.jar` and `chromedriver` files are located in the `/Users/{$USER}/code/selenium/` directory. (if you need these files, ask and they can be sent to you)

One this is done, running selenium is as simple as running the command `selenium` in your terminal - run this in a separate tab to ensure it can continue running in the background while you run any tests that need it. You can always cancel it with `CTRL-C` to stop the selenium server from running.

#### Running Tests:

* [Inside the vagrant box] Run `php bin/behat -p dev-virtualbox` to run the behat tests with the correct profile (that uses selenium) _note: this can take a while as there's lots of browser emulation and interface interaction to do if you run the whole suite._
* [Inside the vagrant box] Run `php bin/phpspec` to run the phpspec test suite