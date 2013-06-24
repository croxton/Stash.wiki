## Installing Stash

1. Copy the stash folder to ./system/expressionengine/third_party/
2. In the CP, navigate to Add-ons > Modules and click the 'Install' link for the Stash module and the Stash extension
3. Create a folder to contain your Stash template files, e.g. 'stash_templates'. Ideally this should be **above** the public webroot of your website.
4. Create a folder to contain your Stash static cache files, e.g. 'stash_cache'. This must be **below** the public webroot of your website. Set permissions to 777 or change the owner of the directory (CHOWN) to the user PHP runs as.
5. Open your webroot index.php file, find the "CUSTOM CONFIG VALUES" section and add the following lines:

        $assign_to_config['stash_file_basepath'] = '/path/to/stash_templates/';
        $assign_to_config['stash_file_sync'] = TRUE; // set to FALSE for production
        $assign_to_config['stash_file_extensions'] = array('html', 'md', 'css', 'js', 'rss', 'xml');
        $assign_to_config['stash_static_basepath'] = '/path/to/static_cache/';
        $assign_to_config['stash_static_url'] = 'http://my_website.com/static_cache/';
        $assign_to_config['stash_static_cache_enabled'] = FALSE; // set to TRUE to enable static caching
        $assign_to_config['stash_cookie'] = 'stashid'; // the stash cookie name
        $assign_to_config['stash_cookie_expire'] = 0; // seconds - 0 means expire at end of session
        $assign_to_config['stash_default_scope'] = 'local'; // default variable scope if not specified
        $assign_to_config['stash_limit_bots'] = TRUE; // stop database writes by bots to reduce load on busy sites
        $assign_to_config['stash_bots'] = array('bot', 'crawl', 'spider', 'archive', 'search', 'java', 'yahoo', 'teoma');

(of course if you're using a custom config bootstrap file, add the config items there instead)

## Upgrading Stash

1. Copy the stash folder to ./system/expressionengine/third_party/
2. In the CP, navigate to Add-ons > Modules and click the 'Run module upgrades' link

## Static cache setup

If you want to use static caching follow these steps:

1. Create a cache directory (e.g. 'static_cache') in your <strong>public webroot</strong> and CHMOD to 777 (or CHOWN to the user PHP runs as).</li>

2. Set 'stash_static_basepath' to the full path of your newly created cache directory in your config.</li>

3. Set 'stash_static_url' to the absolute or root-relative URL of the cache directory in your config.</li>

4. Set 'stash_static_cache_enabled' to TRUE in your config.

5. If you are using [[Mustash]], visit the 'Stash cache rewrite rules' page in Settings to view an auto-generated htaccess file for you to copy and paste into your public webroot. Alternatively, edit the .htaccess file below with the path and url to your static cache directory, and save it in your public webroot. Replace 'site_id' with the id of your site. If you are using MSM, create an .htaccess file for each site and save it in the site's directory.

htaccess file

    <IfModule mod_rewrite.c>
     
    RewriteEngine on    

    #################################################################################
    # START STASH STATIC CACHE

    # Exclude POST requests
    RewriteCond %{REQUEST_METHOD} !=POST

    # Exclude CSS/ACT EE URLs
    RewriteCond %{QUERY_STRING} !^(css|ACT|URL)

    # Remove index.php from conditions
    RewriteCond $1 ^(index.php/)*(.*)(/*)$

    # Check if cached index.html exists
    RewriteCond /path/to/static_cache/site_id/$2/index.html (.*\.(.*))$
    RewriteCond %1 -f

    # Rewrite to the cached page
    RewriteRule ^(index.php/*)*(.*)(/*) http://www.my-site.com/static_cache/site_id/$2/index.%2 [L]

    # END STASH STATIC CACHE RULES
    #################################################################################

    # -------------------------------------------------------------------------------
    # Officially supported method to remove index.php from ExpressionEngine URLs
    # See: http://ellislab.com/expressionengine/user-guide/urls/remove_index.php.html
    # -------------------------------------------------------------------------------

    RewriteCond $1 !\.(gif|jpe?g|png)$ [NC]
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ /index.php/$1 [L]

    </IfModule>