_Cache pruning_ is the process whereby variables that have expired are removed from the cache.

Stash provides a number of configuration options that affect pruning. Calculating the correct values for these is important to "even out" events that affect the cache so that they occur over an extended period of time instead of all at once. 

***

### stash_prune_probability

By default Stash uses a "poor man's cron" to trigger cache pruning periodically. As users browse your website and request pages, Stash effectively rolls a dice to see whether a particular request should trigger pruning. How likely that pruning is triggered by a request is determined by the `stash_prune_probability` value.

To calculate prune probability, first find out how many pages your site serves over a given interval. Look at the peak traffic times for your site, not simply the average. [Google Analytics](http://www.google.com/analytics/) is a good place to start for this data. 

Now decide how often pruning should be triggered. This would usually be **half the smallest refresh period** that you have used for cached items in your templates. 

Then use this formula to calculate the probability:

    m = measured time period in seconds, e.g. 300
    i = desired interval between pruning in seconds, e.g. 900 (15 minutes)
    p = page views recorded in m seconds

    stash_prune_probability = ((m/i) / p) * 100

##### Examples 

Page views measured over 5 mins, and we want a 15 minute pruning interval:

    ~50,000 page views (1000 concurrent users)
    stash_prune_probability: 0.00066

    ~25,000 page views (500 concurrent users)
    stash_prune_probability: 0.00133

    ~5000 page views (100 concurrent users) 
    stash_prune_probability: 0.00666

    ~2,500 page views (50 concurrent users)
    stash_prune_probability: 0.01333

    ~1,250 page views (25 concurrent users)
    stash_prune_probability: 0.02666

    ~500 page views (10 concurrent users) 
    stash_prune_probability: 0.06666

    ~250 page views (5 concurrent users) 
    stash_prune_probability: 0.13333

***

#### Pruning using a CRON job

[Mustash](https://github.com/croxton/Stash/wiki/Mustash) users can setup a CRON or scheduled task to prune the cache periodically

Your crontab line would look something like this, to trigger the pruning script every 15 minutes:

    */15 * * * * wget -qO- 'http://my_website.com/?ACT=123&key=456&prune=1' >/dev/null 2>&1

When using an external CRON, be sure to disable Stash's default "poor man's cron":

    $assign_to_config['stash_prune_enabled'] = FALSE;

***

### stash_invalidation_period
The `stash_invalidation_period` determines the specific time period over which a selection of variables are pruned from the cache, when cache-breaking is triggered. Instead of being deleted immediately, the selected variables are given staggered expiry times which are distributed within the invalidation period, with the time offset corresponding approximately to each variable's initial creation date; this has the effect that older variables expire and rebuild earlier, maintaining the same order in which the variables were first created.

The `stash_invalidation_period` applies to variables deleted with the `{exp:stash:delete}` tag, variables targeted by cache-breaking rules in Mustash and variables deleted using the `Stash::destroy()` method in other custom extensions. 

Setting `stash_invalidation_period` to 0 disables invalidation, and variables will be deleted immediately. This is the recommended value for most situations.

#### Calculating `stash_invalidation_period`
If you make use of static caching, this value should usually be 0, as static html files must be deleted immediately regardless of the value of `stash_invalidation_period`. And/or, if your content editors like to see their changes reflected immediately, you will need to set the value to 0.

Otherwise, busy sites may benefit from setting this value to at around **6x the pruning interval**. For example, if you have calculated the `stash_prune_probability` based on a prune interval of 900 seconds, then set `stash_invalidation_period` to 5400 seconds. This would mean that after editing an entry it would take up to 90 minutes for the changes to apply to the live site.