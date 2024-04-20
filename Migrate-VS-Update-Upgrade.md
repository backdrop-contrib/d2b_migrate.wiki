The name of this module may create some confusion, which could be avoided by understanding this distinction.

Many people use the terms _migrate_, _upgrade_, and _update_ interchangably, which is understandable but also technically incorrect. 

## What is considered a _Migration_

Most people would consider a _migration_ to be the situation where you have a Drupal 7 database and you also have a fresh Backdrop CMS installation, with a separate database. After building out your new or updated site in Backdrop CMS, you can _**selectively**_ "_migrate_" data out of the Drupal 7 database and into the new Backdrop CMS database.

A migration can be a good solution, because:
- it can allow you to pick and choose the data that you wish to move from the old Drupal 7 site to your new Backdrop CMS site,
- it allows you to make decisions about how to restructure that data, if necessary, during the migration.

## What is considered an _Upgrade_ (or _Update_)

Technically speaking, an _upgrade_ or _update_ brings along the entire database from Drupal 7, including any cruft that may no longer be useful. The upgrade/update process then modifies the data in a pre-described fashion to make it compatible with Backdrop, but does not allow for custom changes at this stage in the process (not without writing custom code anyway). Any restructuring or clean-up of your data would need to take place either before or after the upgrade/update process. 

## How the D2B Migrate module works

The D2B Migrate module basically helps you work through the process of deciding which modules and themes your Backdrop CMS site will need and it installs them. It then uses the Backup and Migrate module to import the entire Drupal 7 database directly into Backdrop CMS and it then performs the necessary upgrades (or updates) so that the old Drupal 7 database works in Backdrop CMS. It does so using the `core/update.php` process (which is the same process used when upgrading between minor releases of Backdrop CMS). 

Strictly speaking, and based on the definitions we provided above, one might argue that this module would be better named "D2B Update" or "D2B Upgrade" instead. 

## Conclusions

- An upgrade or update is theoretically easier to do, but less flexible. 
- A migration tends to be more complicated, but also much more flexible. The D2B Migrate module is not the right tool for this option.

