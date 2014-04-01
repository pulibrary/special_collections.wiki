This should be put in the developer's local drush alias file. Typically located in ~/.drush/aliases.drushrc.php. For these aliases to function on your location workstation via SSH you need to have valid public key stored int the /home/drupal/.ssh/authorized_keys files. This allows you to execute commands on the remote server via SSH.

## Local Development Site
```
$aliases['rbsc-local'] = array(
  'root' => '/my-local-path-to-project/rbsc_drupal',
  'uri' => 'http://rbsclocal.princeton.edu', # alias defined in local /etc/hosts
  'path-aliases' => array(
    '%dump-dir' => '/path-to-dump-sql-dump-files/rbsc',
    '%dump' => '/path-to-dump-sql-dump-files/sql_sync_dump.sql',
    '%sites' => '/path-to-drupal-application-root/sites/',
    '%files' => 'sites/default/files', #files path
  ),
  'command-specific' => array (
    'sql-sync' => array (
      'simulate' => '0',
      # ignore the following tables in database dumps
      'structure-tables' => array(
        'custom' => array('cache', 'cache_filter', 'cache_menu', 'cache_page', 'history', 'watchdog'),
      ),
    ),
    'rsync' => array (
      'simulate' => '0',
      'mode' => 'rlptDz',
    ),
  ),
);
```

## Development Server
```
$aliases['rbsc-dev']  = array(
  'uri' => 'http://rbsc-dev.princeton.edu',
  'root' => '/var/www/apps/rbsc-dev',
  'remote-host' => 'rbsc-dev.princeton.edu',
  'remote-user' => 'drupal',
  'ssh-options' => '-o PasswordAuthentication=no -i /your-home-ssh-dir-path/.ssh/your-private-key',
  'path-aliases' => array(
    '%dump-dir' => '/var/www/backups/rbsc-dev/',
    '%dump' => '/var/www/backups/rbsc-dev_sql_sync_dump.sql',
    '%sites' => '/var/www/apps/rbsc-dev/sites/',
    '%files' => 'sites/default/files',
  ),
   'databases' =>
      array (
        'default' =>
        array (
          'default' =>
          array (
            'driver' => 'mysql',
            'username' => 'rbsc_user',
            'password' => 'insert-the-password',
            'port' => '',
            'host' => 'localhost',
            'database' => 'drupal_rbsc_dev',
          ),
       ),
     ),
  'command-specific' => array (
    'sql-sync' => array (
      'simulate' => '0',
    ),
    'rsync' => array (
      'simulate' => '0',
    ),
  ),
);
```

## Staging (will be production)
```
$aliases['rbsc-stage']  = array(
  'uri' => 'http://libwebprod.princeton.edu/rbsc-stage',
  'root' => '/var/www/apps/rbsc-stage',
  'remote-host' => 'libwebprod.princeton.edu',
  'remote-user' => 'drupal',
  'ssh-options' => '-o PasswordAuthentication=no -i /your-home-directory-path/.ssh/your-private-key',
  'path-aliases' => array(
    '%dump-dir' => '/var/www/backups/rbsc-stage/',
    '%dump' => '/var/www/backups/rbsc-stage_sql_sync_dump.sql',
    '%sites' => '/var/www/apps/rbsc-stage/sites/',
    '%files' => 'sites/default/files',
  ),
   'databases' =>
      array (
        'default' =>
        array (
          'default' =>
          array (
            'driver' => 'mysql',
            'username' => 'rbsc_user',
            'password' => 'insert-the-password',
            'port' => '',
            'host' => 'localhost',
            'database' => 'drupal_rbsc_stage',
          ),
       ),
     ),
  'command-specific' => array (
    'sql-sync' => array (
      'simulate' => '1',
    ),
    'rsync' => array (
      'simulate' => '1',
    ),
  ),
);
```

## Define Some Shortcuts
These can be placed outside of an alias definition in the aliases.drushrc.php file. They could be perhaps be better named. 

```
/* Pull Dev to Local */
$options['shell-aliases']['pull-dev-rbsc-files'] = '!drush rsync @rbsc-dev:%files/ @rbsc-local:%files';
$options['shell-aliases']['sync-rbsc-dev-database'] = '!drush sql-sync --no-cache @rbsc-dev @rbsc-local';

/* Pull Staging to Local */
$options['shell-aliases']['pull-stage-rbsc-files'] = '!drush rsync @rbsc-stage:%files/ @rbsc-local:%files';
$options['shell-aliases']['sync-rbsc-stage-database'] = '!drush sql-sync --no-cache @rbsc-stage @rbsc-local';

/* Pull Stage Content and Database to Dev */
/* 
   This first alias not working when run on local machine. Not sure why. Rsync bombs out when both
   aliases are for remote servers
*/
$options['shell-aliases']['pull-stage-dev-rbsc-files'] = '!drush rsync @rbsc-stage:%files/ @rbsc-dev:%files';
$options['shell-aliases']['sync-rbsc-stage-dev-database'] = '!drush sql-sync --no-cache @rbsc-stage @rbsc-dev';
```

## Example Alias Commands

The following will execute in the context of their alias definition.
```
> drush @rbsc-local status
> drush @rbsc-stage cc
> drush @rbsc-local dl ctools
```

## Example: Sync Files and Database content between sites
To use one of be the above shell aliases you need to invoke your local development aliases in the following fashion. 

Copy current Development asset Files in sites/default/files to local site assets sites/default/files.
```
> drush @rbsc-local pull-dev-rbsc-files
You will destroy data from /Users/kevinreiss/Projects/rbsc/rbsc_drupal/sites/default/files and replace with data from drupal@rbsc-dev.princeton.edu:/var/www/apps/rbsc-dev/sites/default/files/
Do you really want to continue? (y/n): y
>
```

Copy current Development Database to Local Dev Database
```
drush @rbsc-local sync-rbsc-dev-database

You will destroy data in drupal_rbsc and replace with data from rbsc-dev.princeton.edu/drupal_rbsc_dev.

You might want to make a backup first, using the sql-dump command.

Do you really want to continue? (y/n): y
>
```