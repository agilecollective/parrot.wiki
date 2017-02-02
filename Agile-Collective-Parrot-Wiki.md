At Agile Collective we have a few different and evolving needs in our local Vagrant based development boxes. Ideally we want to run from the https://github.com/computerminds/parrot repository, but until we can get the various options merged in, we will maintain our own working copy branch here.

Setup and install for the Agile Collective Vagrant users.

The master branch will track the Computer Minds master branch for now. 
The current working branch for Agile Collective developers is the branch called 'working'. 
See https://github.com/agilecollective/parrot/tree/working

Currently this adds a couple of things we use that are not yet in the parent repo: 
1 - nodejs to support using gulp for our front end sass compilation.
2 - a missing php-mysql package that prevents an error when running drush inside the box.

## Install steps

### 1 Clone the repo and check out the 'working' branch

    git clone git@github.com:agilecollective/parrot.git
    cd parrot
    git checkout working

### 2 Create a config.yml

The config.yml page allows us to configure the vagrant box to our own ends.
This is an example of the config.yml file I use:

    sites: "/Users/finn/sites"
    databases: "databases" 
    memory: 2048
    with_gui: false
    ip: "192.168.50.4"
    php_version: "5.6"
    mysql_version: "5.5"
    webroot_subdir: "/web"
    box_name: "Parrot-Trusty"
    varnish_enabled: true
    gulp_enabled: true

For details of each option in config.yml, see https://github.com/computerminds/parrot/wiki/Configuration
Note: the only one that is not documented yet is the gulp_enabled. This installs nodejs and gulp, ready for sass compilation. 

### 3 Vagrant Up!

    vagrant up



   


