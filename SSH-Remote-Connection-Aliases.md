In order to connect to development and production application servers as the "drupal" user via SSH you should set up two new aliases in your ~/.ssh/config file. You should also decide which public/private keypair you want to use for this transcation. The public key will need to be entered in the "authorized keys" file at /home/drupal/.ssh/authorized keys on each server. 

If you need to generate a new key, see https://help.github.com/articles/generating-ssh-keys. 

## Example .ssh/config aliases
```
host drupal_libwebdev
  Hostname libwebdev.princeton.edu
  User drupal
  Identityfile ~/.ssh/my_own_private_key
  ForwardAgent yes

host drupal_libwebprod
  Hostname libwebprod.princeton.edu
  User drupal
  Identityfile ~/.ssh/my_own_private_key
  ForwardAgent yes
``` 

The corresponding "my_own_private_key.pub" needs to be entered into authorized_keys on the server. Once this is done running:

```
ssh drupal_libwebprod
```

should connect you to the server as the drupal user via SSH.