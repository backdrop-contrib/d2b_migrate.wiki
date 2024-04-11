If you are using DDev for local development and wish to connect your Backdrop CMS site directly to your Drupal 7 site using using DDev, here is some helpful information. 

1) Set-up one DDev project for the Drupal 7 site.
2) Set-up another DDev project for the Backdrop CMS site. 
3) When configuring the source database using D2B on your Backdrop CMS site, the host should look like this "ddev-<drupal7projectname>-db
4) The default database name, username, and password are probably all "db"
5) Use port "3306"

![image](https://github.com/backdrop-contrib/d2b_migrate/assets/3144571/c44d3451-ff31-4448-adc8-52ca7b8de49c)
