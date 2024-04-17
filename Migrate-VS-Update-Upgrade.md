The name of this module may create some confusion, which could be avoided by understanding this distinction.

Many people use the terms migrate, upgrade, and update interchangably, which is understandable but also technically incorrect. 

Most people would consider a migration to be a situation in which you have a Drupal 7 database and you have a fresh Backdrop CMS database. After building out your new or updated site in Backdrop CMS you "migrate" your data out of the Drupal 7 database and into the new Backdrop CMS database. 

A migration can be nice, because it can allow you pick and choose the data that you wish to move from the old Drupal 7 site to your new Backdrop CMS site and allows you to make decisions about how to restructure that data, if necessary, during the migration.

In fact, the D2B Migrate module does things differently. The D2B Migrate module basically just helps you work through the process of deciding which modules and themes your Backdrop CMS site will need and installs them. It then uses the Backup and Migrate module to import the entire Drupal 7 database directly into Backdrop CMS and make the upgrades (or updates) necessary for the old Drupal 7 database to work in Backdrop CMS. It does so, using the core/update.php process that we also use to upgrade between minor releases of BackdropCMS. 

Strictly speaking, one might argue that this module would be better named the D2B Update or D2B Upgrade module. 

Technically speaking, an upgrade or update brings along the entire database from Drupal 7, including much cruft that may no longer be useful. The upgrade or update process then modifies the data in a pre-described fashion to make it compatible with Backdrop, but does not allow for custom changes at this stage in the process (without writing custom code). Any restructuring or cleaning of your data, would take place either before or after the upgrade/update process. 

An upgrade or update is theoritically easier to do, but less flexible. 
A migration would be more complicated, but also much more flexible. You would not use the D2B Migrate module for this kind of migration.

