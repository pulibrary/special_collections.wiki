Starter Notes
```
> ssh systems@libweb-{env = dev|prod}.princeton.edu
> sudo su - drupal
> cd /var/www/apps/rbsc-{env = dev|prod}
> git pull origin {branch-you-want-to-deploy}
> drush updatedb {if new code includes a DB update}
> drush features-update {any features who need to be revert to the state of code in the commit - use with caution}
```