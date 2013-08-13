###Check Requirements

Mustash requires ExpressionEngine 2.4+. Some [plugin hooks](Mustash-plugins) require newer versions of ExpressionEngine, so please check that the plugins you want to use are supported by your version of EE, and that your third party modules are up-to-date.

###Install Stash

* Install and configure [Stash](https://github.com/croxton/Stash/wiki/Installing-%26-upgrading) (version 2.3.8 or later is required)

###Upload the Mustash files to your webserver

* Upload the system/expressionengine/third_party/mustash folder to ./system/expressionengine/third_party/
* Upload the themes/third_party/mustash folder to ./themes/third_party/


### Install the Mustash module and extension

In the CP, navigate to Add-ons > Modules and click the 'Install' link for the Mustash module.


###Create an Encryption Key

Use a password generator to generate a strong key composed of random characters. Open your webroot index.php file, find the "CUSTOM CONFIG VALUES" section and enter your key as follows:

    $assign_to_config['encryption_key'] = 'my key'; 

For more information on CodeIgniter's encryption key see: "[Setting your Key](http://codeigniter.com/user_guide/libraries/encryption.html)"


###Configure settings

On the settings screen of Mustash:

* Enter the license number you received when you purchased Mustash.
* Determine which member groups can access Mustash by checking the appropriate checkboxes.
* Check the Mustash plugins that you wish to use in your rules. Only activate plugins for modules that you actually have installed!

![](https://raw.github.com/wiki/croxton/Stash/images/settings.png)


###Optional: setup static caching

[Setup static caching](Static-cache-setup)