The Mustash Varnish plugin can be activated on the Settings screen. Once activated, go to the cache-breaking rules screen and add a rule for each of the two hooks it exposes: `stash_delete` and `stash_flush_cache`. There is usually no need to narrow the rules by scope or bundle, so leave these blank.

The `stash_delete` hook is triggered whenever individual Stash variables are deleted, either manually through the Mustash interface, when variables are deleted by cache-breaking rules attached to editing events, when expired variables are pruned, or with the `{exp:stash:destroy}` tag. If the variable cleared is a page URL (such as a full-page cache), Mustash will send a special header to Varnish that will cause the corresponding Varnish cache item to be _banned_ from it's cache.

The `stash_flush_cache` hook is triggered when the entire cache is deleted, either from the 'Clear cached variables' screen in Mustash or with the `{exp:stash:flush_cache}` tag. In this case Mustash will send a different header to Varnish to ban the cache for the entire domain.

The plugin requires Varnish to be installed on your server, and that some special rules are added to the Varnish VCL file (usually located at `/etc/varnish/default.vcl`) to intercept the two custom headers from Mustash (`EE_PURGE` and `EE_PURGE_URL`). Below is an example of the VCL configuration for a cPanel server running the Unixy Varnish plugin, which is one of the easiest ways to get Varnish up and running.

### Installing Varnish on a cPanel server

The easiest way to get this installed is to buy a licence for the excellent Unixy Varnish plugin for cPanel:
http://www.unixy.net/varnish/

Once you have downloaded the zip from Unixy, upload it to /usr/src. Then SSH into your server and follow the installation instructions provided by Unixy.

When you're done login to WHM and find the new Varnish control panel.

On the advanced configuration page:

* Set Cache time to Live to 300 seconds (go higher if you dare or have heavy traffic).
* Set Memory Cache to 250M (can go up to 2G, depends on how big site is and how much memory you have available).
* Add these URLs using the 'URL opt-out' field: `admin\.php` and `ACT=`. (Add any other URLs you want to exclude from caching, e.g. 'system' if you still have that in your webroot).

Now you need to customize `/etc/varnish/default.vcl`. The code below is adapted from Unixy's config and [this article](http://ellislab.com/blog/entry/making-sites-fly-with-varnish) by Kevin Cupp. It enables the Mustash Varnish plugin or Kevin's Purge extension to purge the Varnish cache when cache-breaking rules are triggered. With Mustash, Varnish cache-breaking is granular: when Stash full page caches are cleared in the CP or cache-breaking is triggered by rules, the corresponding Varnish cache object will be cleared.

Refer to Kevin's article if you want to make further changes to the vcl config such as enabling Edge Side Includes.

Restart Varnish (from WHM control panel) after editing `default.vcl`.

[Note: If you have set a custom `cookie_prefix` in your site config, change `exp_sessionid` to `your_prefix_sessionid` in the code below]

	###################################################
	# Copyright (c) UNIXY  -  http://www.unixy.net    #
	# The leading truly fully managed server provider #
	###################################################

	include "/etc/varnish/cpanel.backend.vcl";

	include "/etc/varnish/backends.vcl";

	# Set passthru ACL logic
	include "/etc/varnish/aggregates/passthru_acl.vcl";

	# mod_security rules
	include "/etc/varnish/security.vcl";

	include "/etc/varnish/iratelimit.vcl";

	sub vcl_recv {

	# Use the default backend for all other requests
	set req.backend = default;

	# Setup the different backends logic
	include "/etc/varnish/acllogic.vcl";

	# Allow a grace period for offering "stale" data in case backend lags
	set req.grace = 5m;

	remove req.http.X-Forwarded-For;
	set req.http.X-Forwarded-For = client.ip;

	# cPanel URLs
	include "/etc/varnish/cpanel.url.vcl";

	# Properly handle different encoding types
	if (req.http.Accept-Encoding) {
		if (req.url ~ "\.(jpg|jpeg|png|gif|gz|tgz|bz2|tbz|mp3|ogg|swf|ico)$") {
			# No point in compressing these
			remove req.http.Accept-Encoding;
		} elsif (req.http.Accept-Encoding ~ "gzip") {
			set req.http.Accept-Encoding = "gzip";
		} elsif (req.http.Accept-Encoding ~ "deflate") {
			set req.http.Accept-Encoding = "deflate";
		} else {
			# unkown algorithm
			remove req.http.Accept-Encoding;
		}
	}

	include "/etc/varnish/ratelimit.vcl";

	# Set up disabled
	include "/etc/varnish/disabled.vcl";

	# Exclude upgrade, install, server-status, etc
	include "/etc/varnish/known.exclude.vcl";

	# Set up exceptions
	include "/etc/varnish/url.exclude.vcl";

	# Set up exceptions
	include "/etc/varnish/debugurl.exclude.vcl";

	# Set up exceptions
	include "/etc/varnish/vhost.exclude.vcl";

	# Set up user defined vhost exceptions
	include "/etc/varnish/aggregates/disable_domains.vcl";

	# Set up IP-based banning
	include "/etc/varnish/aggregates/passthru_ip.vcl";

	# Set up vhost+url exceptions
	include "/etc/varnish/vhosturl.exclude.vcl";

	# Set up cPanel reseller exceptions
	include "/etc/varnish/reseller.exclude.vcl";

	# Restart rule for bfile recv
	include "/etc/varnish/bigfile.recv.vcl";

	# Purge
	if (req.request == "PURGE") {
		if (!client.ip ~ acl127_0_0_1) {error 405 "Not permitted";}
	    return (lookup);
	}

	# Clear the cache for an entire domain
	if (req.request == "EE_PURGE") {
		ban("req.url ~ ^/.*$ && req.http.host == "+req.http.host);
		error 200 "Purged";
	}

	# Clear any cached object that matches the exact req.url
	if (req.request == "EE_PURGE_URL") {
	    ban("req.url == "+req.url+" && req.http.host == "+req.http.host);
	    error 200 "Purged";
	}

	## Default request checks
	if (req.request != "GET" &&
	req.request != "HEAD" &&
	req.request != "PUT" &&
	req.request != "POST" &&
	req.request != "TRACE" &&
	req.request != "OPTIONS" &&
	req.request != "DELETE") {
		return (pipe);
	}

	# Don't cache dynamic content
	if (req.request != "GET" && req.request != "HEAD") {
		return (pass);
	}

	# Don't cache content for logged in users
	if (req.http.Cookie ~ "exp_sessionid") {
		return (pass);
	}

	## Modified from default to allow caching if cookies are set, but not http auth
	if (req.http.Authorization) {
		return (pass);
	}

	include "/etc/varnish/versioning.static.vcl";

	# Remove cookies
	unset req.http.Cookie;

	include "/etc/varnish/slashdot.recv.vcl";
	include "/etc/varnish/aggregates/wp_in.vcl";
	include "/etc/varnish/aggregates/gun_in.vcl";

	return (lookup);
	}

	sub vcl_fetch {

	set beresp.ttl = 40s;
	set beresp.http.Server = " - Web acceleration by http://www.unixy.net/varnish ";

	# Turn off Varnish gzip processing
	include "/etc/varnish/gzip.off.vcl";

	# Grace to allow varnish to serve content if backend is lagged
	set beresp.grace = 5m;

	# Restart rule bfile for fetch
	include "/etc/varnish/bigfile.fetch.vcl";

	# These status codes should always pass through and never cache.
	if (beresp.status == 503 || beresp.status == 500) {
		set beresp.http.X-Cacheable = "NO: beresp.status";
		set beresp.http.X-Cacheable-status = beresp.status;
		return (hit_for_pass);
	}

	if (beresp.status == 404) {
		set beresp.http.magicmarker = "1";
		set beresp.http.X-Cacheable = "YES";
		set beresp.ttl = 20s;
		return (deliver);
	}

	/* Remove Expires from backend, it's not long enough */    
	unset beresp.http.expires;

	if (req.url ~ "\.(js|css|jpg|jpeg|png|gif|gz|tgz|bz2|tbz|mp3|ogg|swf|pdf|ico)$" && ! (req.url ~ "\.(php)") ) {
		unset beresp.http.set-cookie;
		include "/etc/varnish/static.ttl.vcl";
		include "/etc/varnish/aggregates/static_ttl.vcl";
	}
	include "/etc/varnish/slashdot.fetch.vcl"; 
	include "/etc/varnish/aggregates/wp_out.vcl";
	else {
		include "/etc/varnish/dynamic.ttl.vcl";
		include "/etc/varnish/aggregates/dynamic_ttl.vcl";
	}

	/* marker for vcl_deliver to reset Age: */
	set beresp.http.magicmarker = "1";

	# All tests passed, therefore item is cacheable
	set beresp.http.X-Cacheable = "YES";

	return (deliver);
	}

	sub vcl_deliver {

	  # From http://varnish-cache.org/wiki/VCLExampleLongerCaching
	  if (resp.http.magicmarker) {
	     /* Remove the magic marker */
	     unset resp.http.magicmarker;

	     /* By definition we have a fresh object */
	     set resp.http.age = "0";
	   }

	   #add cache hit data
	   if (obj.hits > 0) {
	     #if hit add hit count
	     set resp.http.X-Cache = "HIT";
	     set resp.http.X-Cache-Hits = obj.hits;
	   }
	else {
	     set resp.http.X-Cache = "MISS";
	   }
	   
	   # cache object url
	   set resp.http.X-Url = req.url;

	}

	sub vcl_error {

	if (obj.status == 503 && req.restarts < 5) {
	set obj.http.X-Restarts = req.restarts;
	return (restart);
	}

	}

	# Added to let users force refresh
	sub vcl_hit {

	if (req.request == "PURGE") {
		purge;
		error 200 "Purged";
	}

	if (obj.ttl < 1s) {
		return (pass);
	}

	if (req.http.Cache-Control ~ "no-cache") {
	# Ignore requests via proxy caches,  IE users and badly behaved crawlers
	# like msnbot that send no-cache with every request.
	if (! (req.http.Via || req.http.User-Agent ~ "bot|MSIE|HostTracker")) {
		set obj.ttl = 0s;
		return (restart);
	} 
	}

	return (deliver);

	}

	sub vcl_hash {

		hash_data(req.http.cookie);
	}

	sub vcl_miss {

	if (req.request == "PURGE") {
		purge;
		error 200 "Purged";
	}
	}