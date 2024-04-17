This page is a collection of "issues" that you might encounter while progressing through a Drupal to Backdrop upgrade, using this module. Not every issue you might encounter is specific to this module or even specific to the Backdrop upgrade process. Some issues might be specific to your operating system or the development tools you are using. 

Please, help edit this page and add any issues you encountered using D2B, along with ideas on how to get around them.

____

## Database Analysis

### Download Available Projects

This does not always download all available projects on the first try. You may need to run this 2-3 times to get all available modules.

![image](https://github.com/backdrop-contrib/d2b_migrate/assets/3144571/2343e4d8-25f7-4969-a8ca-de4530ba0a49)

### Problematic Modules

* Google Analytics - the project name for Drupal 7 was ``google_analytics`` and for Backdrop CMS it is ``googleanalytics``. For this reason, the Google Analytics module does not load properly during upgrade. You can download and upgrade this module after the upgrade is complete.

____

## Backup Files

This step may or may not work for you. We recommend simply copying the files directory from the Drupal 7 site to it's new location in Backdrop CMS and then skipping to the next step.

![image](https://github.com/backdrop-contrib/d2b_migrate/assets/3144571/f6580f39-b7c4-4613-8a98-d8bdafe82286)

____

## Final Upgrade

### Security notice: Backup and Migrate will not save backup files to the server because the destination directory is publicy accessible. 

This problem is not specific to the D2B Migrate module, but is an issue with Backup and Migrate. This simply means that you need make sure the file permissions for your private files directory is not accessible to the public. On a Mac this can be edited through the Directory settings in the user interface. On Linux, I used the command line (chmod) to set my directory permissions to '750'.  
