### Installing Stash

1. [Download the latest version of Stash](https://github.com/croxton/Stash/archive/dev.zip), un-zip it, and move the system/expressionengine/third_party/stash folder to ./system/expressionengine/third_party/
2. In the CP, navigate to Add-ons > Modules and click the 'Install' link for the Stash module and the Stash extension
3. Create a folder to contain your Stash template files, e.g. 'stash_templates'. Ideally this should be **above** the public webroot of your website.
4. Create a folder to contain your Stash static cache files, e.g. 'stash_cache'. This must be **below** the public webroot of your website. Set permissions to 777 or change the owner of the directory (CHOWN) to the user PHP runs as.
5. Open your webroot index.php file, find the "CUSTOM CONFIG VALUES" section and add the following lines:

        $assign_to_config['stash_file_basepath'] = '/path/to/stash_templates/';
        $assign_to_config['stash_file_sync'] = TRUE; // set to FALSE for production
        $assign_to_config['stash_file_extensions'] = array('html', 'md', 'css', 'js', 'rss', 'xml');
        $assign_to_config['stash_static_basepath'] = '/path/to/static_cache/';
        $assign_to_config['stash_static_url'] = '/static_cache/'; // should be a relative url
        $assign_to_config['stash_static_cache_enabled'] = FALSE; // set to TRUE to enable static caching
        $assign_to_config['stash_cookie'] = 'stashid'; // the stash cookie name
        $assign_to_config['stash_cookie_expire'] = 0; // seconds - 0 means expire at end of session
        $assign_to_config['stash_default_scope'] = 'local'; // default variable scope if not specified
        $assign_to_config['stash_limit_bots'] = TRUE; // stop database writes by bots to reduce load on busy sites
        $assign_to_config['stash_bots'] = array('bot', 'crawl', 'spider', 'archive', 'search', 'java', 'yahoo', 'teoma');
        $assign_to_config['stash_prune_enabled'] = TRUE; // set FALSE if you trigger pruning with a CRON/scheduled task (via Mustash API)
        $assign_to_config['stash_prune_probability'] = .4;  // % chance that a request initiates cache pruning
        $assign_to_config['stash_regen_enabled'] = TRUE; // expiring cache items will regenerate automatically 
        $assign_to_config['stash_regen_probability'] = .8;  // % chance that a request initiates cache regeneration
        $assign_to_config['stash_invalidation_period']  = 0;  // duration of cache invalidation in seconds for variables deleted explicitly with Stash::destroy()
        $assign_to_config['stash_parse_if_in']  = FALSE;  // enable parsing of {if var IN (1|2|3)...{/if} style conditionals in Stash templates
        # $assign_to_config['stash_var_prefix'] = 'preview-'; // apply a prefix to all saved variables, useful for entry previews

       (of course if you're using a custom config bootstrap file, add the config items there instead)

6. If you want to use static file caching with Stash, follow the [[static cache setup]] guide.

### Upgrading Stash

1. Copy the stash folder to ./system/expressionengine/third_party/
2. In the CP, navigate to Add-ons > Modules and click the 'Run module upgrades' link
3. Check that you have all the config settings listed above in your webroot index.php file (or config bootstrap, if you use one)


***

### Cache pruning

Cache pruning is the process whereby variables that have expired are removed from the cache ("pruned"). Regeneration is the process whereby variables that are about to expire are regenerated from the original template tags.

Calculating the correct values for these processes is important to "even out" events that affect the cache so that they occur over an extended period of time and not all at once. This can help prevent [cache stampedes](http://en.wikipedia.org/wiki/Cache_stampede). 

#### Calculating cache pruning / cache regeneration values
To calculate prune probability, first find out how many pages your site serves over a given interval. It's important to look at the peak traffic times for your site, not simply the average. [Google Analytics](http://www.google.com/analytics/) is a good place to start for this data.

    m = measured time period in seconds, e.g. 300
    i = desired interval between pruning in seconds, e.g. 15
    p = page views recorded in m seconds

    probability = ((m/i) / p) * 100

Regeneration probability should usually be around 2 x prune probability to be effective, but can be reduced for sites with only a few templates / cached items.

Examples: page view measured over 5 mins, and we want to get a 15 second pruning interval:

    ~50,000 page views (1000 concurrent users)
    stash_prune_probability: 0.04
    stash_regen_probability: 0.08

    ~25,000 page views (500 concurrent users)
    stash_prune_probability: 0.08
    stash_regen_probability: 0.16

    ~5000 page views (100 concurrent users) 
    stash_prune_probability: 0.4
    stash_regen_probability: 0.8

    ~2,500 page views (50 concurrent users)
    stash_prune_probability: 0.8
    stash_regen_probability: 1.6

    ~1,250 page views (25 concurrent users)
    stash_prune_probability: 1.6
    stash_regen_probability: 3.2

    ~500 page views (10 concurrent users) 
    stash_prune_probability: 4
    stash_regen_probability: 8

    ~250 page views (5 concurrent users) 
    stash_prune_probability: 8
    stash_regen_probability: 16

#### Pruning using a CRON job

[Mustash](https://github.com/croxton/Stash/wiki/Mustash) users can setup a CRON or scheduled task to prune the cache periodically, and set `stash_prune_enabled = FALSE;`

Your crontab line would look something like this, to trigger the pruning script every minute:

    */1 * * * * wget 'http://my_website.com/?ACT=123&key=456&prune=1'

#### Calculating  the stash_invalidation_period ("soft deletes")
The `stash_invalidation_period` determines the specific time period over which a selection of variables are removed from the cache, when cache-breaking is triggered. The variables selected for deletion are given staggered expiry times which are distributed within the invalidation period, with the time offset corresponding approximately to each variable's initial creation date; this has the effect that older variables expire and rebuild earlier, maintaining the same order in which the variables were first created.

The `stash_invalidation_period` applies to variables deleted with the `{exp:stash:delete}` tag, variables targeted by cache-breaking rules in Mustash and variables deleted using the Stash::destroy() method in other custom extensions.

If you make use of static caching, then this value should usually be 0, as static html files must be deleted immediately regardless of the value of `stash_invalidation_period`. Otherwise, busy sites will benefit from setting this value to at least 6x the pruning interval (e.g. if you are working to a prune interval of every 15 seconds, then set `stash_invalidation_period` to 90 seconds).