The Mustash Varnish plugin can be activated on the Settings screen. Once activated, go to the cache-breaking rules screen and add a rule for each of the two hooks it exposes: `stash_delete` and `stash_flush_cache`. There is usually no need to narrow the rules by scope or bundle, so leave these blank.

The `stash_delete` hook is triggered whenever individual Stash variables are deleted, either manually through the Mustash interface, when variables are deleted by cache-breaking rules attached to editing events, when expired variables are pruned, or with the `{exp:stash:destroy}` tag. If the variable cleared is a page URL (such as a full-page cache), Mustash will send a special header to Varnish that will cause the corresponding Varnish cache item to be _banned_ from it's cache.

The `stash_flush_cache` hook is triggered when the entire cache is deleted, either from the 'Clear cached variables' screen in Mustash or with the `{exp:stash:flush_cache}` tag. In this case Mustash will send a different header to Varnish to ban the cache for the entire domain.

The plugin requires Varnish to be installed on your server, and that some special rules are added to the Varnish VCL file (usually located at `/etc/varnish/default.vcl`) to intercept the two custom headers from Mustash (`EE_PURGE` and `EE_PURGE_URL`). 

### default.vcl

* If you have set a custom `cookie_prefix` in your site config, change `exp_sessionid` to `your_prefix_sessionid` in the code below.

* If you have renamed `admin.php`, change the references to it in the code below with the new filename.

* You may want to customise the TTL and grace periods.

* You may wish to add additional paths to be excluded from caching, e.g `/members`.

####Varnish 3.x

        # Configure backend with probing
        backend default {
            .host = "127.0.0.1";
            .port = "8080";
            .probe = { 
                .url = "/";
                .timeout = 34 ms; 
                .interval = 1s; 
                .window = 10;
                .threshold = 8;
            }
        }

        sub vcl_recv {

        	# Request headers from user
        	
          	# Forward client IP to backend
          	remove req.http.X-Forwarded-For;
        	set req.http.X-Forwarded-For = client.ip;
          	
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
          
          	# Only deal with GET and HEAD by default - don't cache dynamic content
          	if (req.request != "GET" && req.request != "HEAD") {
          		return (pass);
          	}
          
          	# Don't cache these paths
          	# Don't cache Expressionengine logged-in user sessions
          	if (req.url ~ "^/admin\.php" ||
          		req.url ~ "ACT=" ||
          		req.http.Cookie ~ "exp_sessionid") 	
          	{
        		return (pass);
          	}
          		
          	# Remove cookies
          	unset req.http.Cookie;

          	# Allow a grace period for offering "stale" data in case backend lags
        	if (req.backend.healthy) {
            	set req.grace = 30s;
          	} else {
            	set req.grace = 1h;
          	}	
          
          	return (lookup);
        }

        sub vcl_fetch {

        	# Response headers from backend 

        	# These status codes should always pass through and never cache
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

        	# Marker for vcl_deliver to reset age:
        	set beresp.http.magicmarker = "1";
        	
        	# Check if the requested page is cacheable
        	if (bereq.url !~ "^/admin\.php" && 
        		bereq.url !~ "ACT=" && 
        		bereq.http.Cookie !~ "exp_sessionid" &&
        		(bereq.request ~ "GET" || bereq.request ~ "HEAD")) {
        			
        			/* Remove set-cookies from response */
        			unset beresp.http.set-cookie;
        			set beresp.http.X-Cacheable = "YES";
        		
        			/* Remove expires header from response */    
        			unset beresp.http.expires;
        	}
        	else
        	{
        		set beresp.http.X-Cacheable = "NO";
        	}

        	# Our cache TTL
            if (bereq.url ~ "\.(js|css|jpg|jpeg|png|gif|gz|tgz|bz2|tbz|mp3|ogg|swf|pdf|ico)$" && ! (req.url ~ "\.(php)") ) {
                /* TTL for static files */
                set beresp.ttl = 20m;
            } else {
                /* standard TTL */
                set beresp.ttl = 5m;
            }
            
            # Grace period
            set beresp.grace = 1h;

            return(deliver);
        }

        sub vcl_deliver {
        	
        	# From http://varnish-cache.org/wiki/VCLExampleLongerCaching
          	if (resp.http.magicmarker) {
             	/* Remove the magic marker */
             	unset resp.http.magicmarker;

             	/* By definition we have a fresh object */
             	set resp.http.age = "0";
           	}

           	# Add cache hit data
        	if (obj.hits > 0) {
             	# if hit add hit count
             	set resp.http.X-Cache = "HIT";
             	set resp.http.X-Cache-Hits = obj.hits;
        	}
        	else 
        	{
        		set resp.http.X-Cache = "MISS";
           	}

           	# Add cache object url
           	set resp.http.X-Url = req.url;
           
        	return (deliver);
        }

####Varnish 4.x

        import std;

        # Configure backend with probing
        backend default {
            .host = "127.0.0.1";
            .port = "8080";
            .probe = { 
                .url = "/";
                .timeout = 34 ms; 
                .interval = 1s; 
                .window = 10;
                .threshold = 8;
            }
        }

        sub vcl_recv {

            # Request headers from user
            
            # Forward client IP to backend
            remove req.http.X-Forwarded-For;
            set req.http.X-Forwarded-For = client.ip;
            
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
          
            # Only deal with GET and HEAD by default - don't cache dynamic content
            if (req.request != "GET" && req.request != "HEAD") {
                return (pass);
            }
          
            # Don't cache these paths
            # Don't cache Expressionengine logged-in user sessions
            if (req.url ~ "^/admin\.php" ||
                req.url ~ "ACT=" ||
                req.http.Cookie ~ "exp_sessionid")  
            {
                return (pass);
            }
                
            # Remove cookies
            unset req.http.Cookie;

            # Set default grace
            set req.http.grace = "none";
          
            return (lookup);
        }

        sub vcl_backend_response {

            # Response headers from backend 

            # These status codes should always pass through and never cache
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

            # Marker for vcl_deliver to reset age:
            set beresp.http.magicmarker = "1";
            
            # Check if the requested page is cacheable
            if (bereq.url !~ "^/admin\.php" && 
                bereq.url !~ "ACT=" && 
                bereq.http.Cookie !~ "exp_sessionid" &&
                (bereq.request ~ "GET" || bereq.request ~ "HEAD")) {
                    
                    /* Remove set-cookies from response */
                    unset beresp.http.set-cookie;
                    set beresp.http.X-Cacheable = "YES";
                
                    /* Remove expires header from response */    
                    unset beresp.http.expires;
            }
            else
            {
                set beresp.http.X-Cacheable = "NO";
            }

            # Our cache TTL
            if (bereq.url ~ "\.(js|css|jpg|jpeg|png|gif|gz|tgz|bz2|tbz|mp3|ogg|swf|pdf|ico)$" && ! (req.url ~ "\.(php)") ) {
                /* TTL for static files */
                set beresp.ttl = 20m;
            } else {
                /* standard TTL */
                set beresp.ttl = 5m;
            }
            
            # Grace period on incoming objects
            set beresp.grace = 1h;

            return(deliver);
        }

        sub vcl_hit {
            if (obj.ttl >= 0s) {
                # normal hit
                return (deliver);
            }
            # We have no fresh fish. Lets look at the stale ones.
            if (std.healthy(req.backend_hint)) {
                # Backend is healthy. Limit age to 10s.
                if (obj.ttl + 10s > 0s) {
                    set req.http.grace = "normal(limited)";
                    return (deliver);
                } else {
                    # No candidate for grace. Fetch a fresh object.
                    return(fetch);
                }
            } else {
                # backend unhealthy - use full grace
                if (obj.ttl + obj.grace > 0s) {
                    set req.http.grace = "full";
                    return (deliver);
                } else {
                    # no graced object.
                    return (fetch);
                }
            }
        }

        sub vcl_deliver {
            
            # From http://varnish-cache.org/wiki/VCLExampleLongerCaching
            if (resp.http.magicmarker) {
                /* Remove the magic marker */
                unset resp.http.magicmarker;

                /* By definition we have a fresh object */
                set resp.http.age = "0";
            }

            # Add cache hit data
            if (obj.hits > 0) {
                # if hit add hit count
                set resp.http.X-Cache = "HIT";
                set resp.http.X-Cache-Hits = obj.hits;
            }
            else 
            {
                set resp.http.X-Cache = "MISS";
            }

            # Add cache object url
            set resp.http.X-Url = req.url;

            # Copy grace header from request
            set resp.http.grace = req.http.grace;
           
            return (deliver);
        }

### Installing Varnish on a cPanel server

Unixy sell a Varnish plugin for cPanel, which provides a handy control panel for managing Varnish:
http://www.unixy.net/varnish/

Once you have downloaded the zip from Unixy, upload it to /usr/src. Then SSH into your server and follow the installation instructions provided by Unixy.

When you're done login to WHM and find the new Varnish control panel.

On the advanced configuration page:

* Set Cache time to Live to 300 seconds (go higher if you dare or have heavy traffic).
* Set Memory Cache to 250M (can go up to 2G, depends on how big site is and how much memory you have available).
* Add these URLs using the 'URL opt-out' field: `admin\.php` and `ACT=`. (Add any other URLs you want to exclude from caching, e.g. 'system' if you still have that in your webroot).

Now you will need to customize `/etc/varnish/default.vcl`. Unixy's `default.vcl` contains some additional includes that you should leave in the config, but you should be able to copy and pasted the relevant rules from the config above. Restart Varnish (from WHM control panel) after editing default.vcl.