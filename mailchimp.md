The [Mailchimp](http://drupal.org/project/mailchimp) module hooks into existing Mailchimp accounts and, along with the included Webform Mailchimp module, allows for an automatic "sign up" checkbox on webforms that will send their information to the Mailchimp account.

The following instructions are for mailchimp 7.x-2.12, which is the last stable build of the 2.x branch. A 3.x branch is available at the time of this writing, but there is a lack of proper documentation for configuration of the necessary libraries.

Installation
------------
1. `drush dl mailchimp-7.x-2.12`
2. `drush en mailchimp`
3. Download the [necessary libraries](http://apidocs.mailchimp.com/api/downloads/mailchimp-api-class.zip)
4. Unzip the downloaded files and place them in the site's specific libraries folder. You can delete the examples folder if you want. The proper folder structure is:

>libraries

>>mailchimp

>>>MCAPI.class.php

>>>README

Configuration
-------------
Go to `yoursite.com/admin/config/services/mailchimp` and input the API key for the Mailchimp account.

* This can be found at `/account/api/`.
* Make sure there are no extra spaces in the pasted key.
* Using a secure connection can cause issues with responding to the Mailchimp API. Uncheck this unless it is confirmed to work while checked.

To add the ability to have webforms auto-add emails to a list:

1. Enable the Webform Mailchimp module.
2. Add a field of type "Mailchimp" to the webform.
3. Select the list from the available options.
4. Select the email field to pull from, if one exists.
5. Select the appropriate "checked by default", "hide the checkbox", and "label" settings.

Form submissions should now populate in the List subscribers.

Pitfalls
--------

* The library files need to have the appropriate User and Group settings. Set them both to www-data.
* Any 3.x version of the module uses a completely different library with a different file structure. Due to the lack of documentation on the new library, at this time we will continue to use the most stable and feature rich version of the 2.x branch.