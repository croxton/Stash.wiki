_Cache pruning_ is the process whereby variables that have expired are removed from the cache ("pruned"). _Regeneration_ is the process whereby variables that have expired are regenerated from the original template tags.

Stash provides a number of configuration options that affect these processes. Calculating the correct values for these is important to "even out" events that affect the cache so that they occur over an extended period of time instead of all at once. This can be crucial in preventing [cache stampedes](http://en.wikipedia.org/wiki/Cache_stampede). 

#### Calculating cache pruning / cache regeneration values
To calculate prune probability, first find out how many pages your site serves over a given interval. It's important to look at the peak traffic times for your site, not simply the average. [Google Analytics](http://www.google.com/analytics/) is a good place to start for this data.

    m = measured time period in seconds, e.g. 300
    i = desired interval between pruning in seconds, e.g. 15
    p = page views recorded in m seconds

    stash_prune_probability = ((m/i) / p) * 100

Regeneration probability should usually be around 2 x prune probability to be effective, but can be reduced for sites with only a few templates / cached items.

##### Examples 

Page views measured over 5 mins, and we want a 15 second pruning interval:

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

The `stash_invalidation_period` applies to variables deleted with the `{exp:stash:delete}` tag, variables targeted by cache-breaking rules in Mustash and variables deleted using the `Stash::destroy()` method in other custom extensions.

If you make use of static caching, then this value should usually be 0, as static html files must be deleted immediately regardless of the value of `stash_invalidation_period`. Otherwise, busy sites will benefit from setting this value to at least 6x the pruning interval. For example, if you are working to a prune interval of 15 seconds, then set `stash_invalidation_period` to 90 seconds).