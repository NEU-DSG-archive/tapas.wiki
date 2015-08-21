To run tapas, tapas_rails and eXist database together in the virtual machine provided by [plattr](github.com/neu-dsg/plattr), execute the following steps: 

Ensure the following services are running: 
1. httpd
2. memcached
3. mysqld
4. redis-server


## Running Rails 

Tapas_rails now runs off of [Phusion Passenger](https://www.phusionpassenger.com/).  This means that if httpd is running tapas_rails is running as well. 

### Starting Jetty 

However, tapas_rails does have two dependencies that you have to start manually, the jetty server and the resque workers queue.  

**If you currently do not have a /home/vagrant/tapas_rails/jetty directory - execute the following commands:**
``` sh
~ $ cd tapas_rails
~/tapas_rails $ rails g hydra:jetty 
~/tapas_rails $ rake jetty:start
```

If you already have a /home/vagrant/tapas_rails/jetty directory, you may instead only execute (again from the tapas_rails directory) the `rake jetty:start` command.  

### Starting Resque Workers

To start your workers, run the following command from the tapas_rails directory in a new window.  If you have job related problems, note that errors encountered during job runs will be outputted to this window.

`QUEUE=* rake environment resque:work`

### Ensuring that tapas_rails works: 

To check if jetty is working properly:

1. Browse to localhost:8986/solr/.  You should see three cores running, called development, test, and drupal.
2. Browse to localhost:8986/fedora/ and ensure you see something other than a blank page or an error message.
3. Browse to rails_api.localhost:8080 - this should show you the default Welcome To Rails page. 

## Running eXist 

### Verify eXist installation

eXist configuration and installation is currently a two step process.  The first thing you should do is verify that the default eXist install that occurs as part of plattr being brought up works.  You can do this by navigating to `localhost:8848/exist/` and verifying that the eXist main page shows up, and that you can log in with the default administrator credentials.  

### Install missing FunctX dependency 

Next, as a temporary measure, you must manually enable the "FunctX library" package in eXist.  To do this, navigate to the eXist homepage (localhost:8848/exist/) and sign in as the administrator user with credentials 'admin' and 'dsgT@pas'.  Open the package manager window, and find the FunctX Library package (visible either in the 'all' or 'available' view) and click the install button that appears when you hover over it.  

### Install the tapas-xq application 

Next, you must install the tapas-xq package into eXist.  Follow the steps linked in [the tapas-xq readme](https://github.com/NEU-DSG/tapas-xq) to get the tapas-xq package running in eXist.  This is a very easy process.  

### Verify eXist installation 

To verify that this is working, navigate to the tapas_rails directory and run the following command: 

`rspec spec/actions/exist` 

If everything has happened as expected, these tests should all pass.  

## Running Tapas 

## Making rails_api.localhost and drupal.localhost accessible on your desktop 

If you wish to access rails_api.localhost and drupal.localhost on your host machine (at of course whichever port these are accessible on), you will need to edit your /etc/hosts file to have the following line: 

```
# The rest of the /etc/hosts file 
# .
# .
# . 
127.0.0.1 rails_api.localhost drupal.localhost
```

## Drupal Setup

The first time you run 'vagrant up'  you'll need to do a little Drupal configuration. Make sure the Jquery Update module is enabled at /admin/modules. Then go to /admin/appearance and enable the Bootstrap Theme and then enable the Tapas theme and set it to the default. You'll also want to uncheck the box that says 'Use the administration theme when editing or creating content'