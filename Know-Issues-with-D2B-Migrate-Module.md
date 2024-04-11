## Database Analysis

### Download Available Projects

This does not always download all available projects on the first try. You may need to run this 2-3 times to get all available modules.

![image](https://github.com/backdrop-contrib/d2b_migrate/assets/3144571/2343e4d8-25f7-4969-a8ca-de4530ba0a49)

### Problematic Modules

* Google Analytics - the project name for Drupal 7 was ``google_analytics`` and for Backdrop CMS it is ``googleanalytics``. For this reason, the Google Analytics module does not load properly during upgrade. You can download and upgrade this module after the upgrade is complete.

## Backup Files

This step may or may not work for you. We recommend simply copying the files directory from the Drupal 7 site to it's new location in Backdrop CMS and then skipping to the next step.

![image](https://github.com/backdrop-contrib/d2b_migrate/assets/3144571/f6580f39-b7c4-4613-8a98-d8bdafe82286)
