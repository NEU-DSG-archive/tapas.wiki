To run tapas, tapas_rails and eXist database together in the virtual machine provided by [plattr](github.com/neu-dsg/plattr), execute the following steps: 

Ensure the following services are running: 
1. httpd
2. memcached
3. mysqld
4. redis-server

Execute the following commands from your tapas_rails root directory, which is by default /home/vagrant/tapas_rails.  Note that 1 and 3 each require their own window to run in, and that in an environment where you might want to debug something this isn't bad. 

1. ````rails server````
2. ````rake jetty:start````
3. ````QUEUE=* rake environment resque:work````

If the provisioning server did the right thing you should see the rails server starting text when you execute command 1, a notification that jetty is already running (or jetty starting) for command 2, and no output for command 3.  To test that tapas is running correctly hit localhost:8080/tapas and localhost:8080/tapas/tapas-projects.  If both of these urls are accessible you should be all set (barring infinite other bugs that might exist in a dev environment).

To check if jetty is working properly:

1. Browse to localhost:8986/solr/.  You should see three cores running, called development, test, and drupal.
2. Browse to localhost:8986/fedora/ and ensure you see something other than a blank page or an error message.
3. Browse to localhost:8986/exist/apps/dashboard/ and ensure you see something other than a blank page or an error message. 