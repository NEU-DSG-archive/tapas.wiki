1. SSH into yourusername@tapas.neu.edu (Ask Karl for an account if you don't have one) - you need root permissions to do this. 
2. Halt the web server - ````sudo apachectl graceful-stop````
2. Go into the /var/www/html/ directory
3. Recursively update the permissions on the ptapas directory to have you listed as the file owner of everything - ````sudo chown -R yourusername ptapas/````
4. Run ````git pull origin master```` from within /var/www/html/ptapas to get the latest code changes
5. Set ownership back to user tapas-drupal - ````chown -R tapas-drupal ptapas/````
6. Restart the server with ````sudo apachectl start````