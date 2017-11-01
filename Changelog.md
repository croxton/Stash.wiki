## 3.0.6 (EE3 / EE4)
**Released November 1, 2017**

* EE4 compatibility.


## 2.7.1 (EE2) / 3.0.5 (EE3)
**Released February 2, 2017**

Bug fixes

* Changed the way Stash session cookie data is encoded to prevent tampering.

## 3.0.4 (EE3)
**Released October 20, 2016**

Bug fixes

When using the Stash API in your own add-ons, Stash will sometimes need to instantiate a new template parser object. Overloading ee()->TMPL now uses ee()->set() instead of directly replacing the object and throwing a deprecated notice in EE.

## 2.7.0 (EE2) / 3.0.3 (EE3)
**Released July 27, 2016**

Enhancements

* Added a configuration variable `stash_static_character_blacklist` for blacklisting characters in directory names created by static caching. Primarily useful for websites hosted on Windows servers where certain characters are forbidden in directory names. 

## 2.6.9 (EE2) / 3.0.2 (EE3)
**Released April 15, 2016**

Enhancements

* New hook: `stash_prune`. Allows third-party extensions to be called when the stash cache is periodically pruned of expired variables.

## 2.6.8 (EE2) / 3.0.1 (EE3)
**Released January 25, 2016**

Enhancements

* Performance improvement: we now cache the result of calls to EE_URI when parsing the `@URI` pointer in the context parameter, to avoid costly and redundant object instantiation. Fixes [140](/croxton/stash/issues/140) (HT @leevigraham)

* Added `stash_static_cache_index` config option, to allow Stash to be used as an index only, when static caching (i.e. no variable data is saved, instead we just save the metadata about the variable). This avoids bloating the database unnecessarily when static caching is used for many thousands of pages.

Bug fixes

* Fixed a bug where `{exp:stash:not_found}` would return a SSL certificate validation error when returning a 404 over `https://`.


## 3.0.0 (EE3)
**Released October 13, 2015**

* Initial release for ExpressionEngine 3.

## 2.6.7
**Released September 15, 2015**

Bug fixes

* Fixed a [bug](/croxton/stash/issues/136) where static caching using an embed left some late-parsed global variables un-parsed in the cached page.

Enhancements

* Added `uri=""` parameter to `{exp:stash:static}` to allow the cache URI to be overridden. Should only be used in conjunction with custom `.htaccess` rules that rewrite to the altered URI.


## 2.6.6
**Released August 10, 2015**

Bug fixes

* Fixed a regression introduced in 2.6.5 where static cached pages were not fully parsed by third party add-ons that make use of the `template_post_parse` hook.

## 2.6.5
**Released July 16, 2015**

* Stash now isolates it's own recursive template parsing routines to prevent redundant calls to extensions used by other add-ons on the `template_post_parse` and `template_fetch_template` hooks. This has a significant performance benefit for users of Structure in particular, who have large numbers of pages.

## 2.6.4
**Released June 8, 2015**

Bug fixes
* Fixed a regression introduced in v2.6.3 where Stash would initiate an unnecessary file read for embeds set to `process="start"` even after the template was cached.

Enhancements
* New `escape` parameter: `{exp:stash:extend name="my_block" with="my_partial" escape="yes"}`, will automatically escape the referenced template from caching, so the same partial can be used in templates with or without full page caching.
* New parameters: `logged_in_only="yes"` and `logged_out_only="yes"` for `{exp:stash:cache}`
* New parameter `requires="another_block_or_variable"` for `{exp:stash:block}`, to conditionally show the block only when another block or variable exists.
* Automated removal of `{stash:nocache}` tags when caching is disabled or static caching.
* New feature: `{exp:stash:static}` now accepts the `refresh=""` parameter for time-limited static caching. (Requires Mustash)

## 2.6.3
**Released May 6, 2015**

Enhancements
* Add `stash_cookie_enabled` config option, to allow the Stash cookie to be disabled when user-scoped caching is not required.
* A more concise syntax for defining blocks is now possible using additional tagparts, e.g. `{exp:stash:block:main}...{/exp:stash:block:main}` defines the block "block:main"


## 2.6.2
**Released March 13, 2015**

Bug fixes
* Fixed a [bug](https://devot-ee.com/add-ons/support/stash/viewthread/14711) with `{exp:stash:append_list}` and `{exp:stash:prepend_list}` that contain nested lists not capturing data. 

Enhancements
* Added `stash_default_refresh` config option, to determine the default expiry time of a variable when the `refresh=""` parameter is not used. **Make sure you set this value in your config after upgrading**; previously the default hardcoded value was 1440, it is now 0 (never expires).

* Added `stash_query_strings` config option, to control whether the query string is included in the cache key when caching pages or using the `@URI` pointer. **By default this value is now `FALSE`, so if you relied on this feature previously be sure to set it to `TRUE`**.

## 2.6.1
**Released January 5, 2015**

Bug fixes
* Fixed a bug with static cache clearing the entire directory instead of targetted files when using cache-breaking rules. 
* Corrected a bug in `{exp:stash:cache}` that prevented a custom context being used for cached items.

## 2.6.0
**Released November 26, 2014**

Features
* New tag: reliable 404 handling with [`{exp:stash:not_found}`](/croxton/Stash/wiki/%7Bexp%3Astash%3Anot_found%7D)
* Added the `limit=""` parameter to `{exp:stash:split_list}`

## 2.5.9
**Released October 23, 2014**

Enhancements
* Replaced multiple instances of EE's `assign_variables()` function with more efficient regular expressions. This dramatically improves performance when setting large lists, and speeds up Stash parsing in general. HT [@GDmac](https://github.com/GDmac) - see [#121](/croxton/Stash/issues/121).

* Improved the way Stash sets embed variables for extended templates. Now variables are created at the instance the embed is parsed. This allows multiple instances of the same extended template to have separate embed variables.

* Improved HTMl compression with `compress="yes"`.

Features
* `compress="yes"` and the other string formatting functions can now be used with static caching.

Bug fixes
* Fixed a bug when using the backspace parameter with `{exp:stash:get_list}` where the trimmed string contains a `}`.

## 2.5.8
**Released September 30, 2014**

Bug fixes
* Fixed a bug where comments were not being removed prior to parsing in regions wrapped by `{exp:stash:cache}`

* Fixed a bug where the `$user_vars` array was not declared ([#116](/croxton/Stash/issues/116))

* Fixed a bug where parsing of if/else conditionals in EE 2.9 caused a PHP notice error ([#117](/croxton/Stash/issues/117))

* Fixed a bug where if/else conditionals were being parsed prematurely in EE 2.9 ([#118](/croxton/Stash/issues/118))

## 2.5.7
**Released August 14, 2014**

Features
* Cache pruning now triggers the `stash_delete` hook. As a consequence, corresponding cache items in the static cache and/or Varnish cache can now be invalidated ("soft deleted") over a prolonged time period, rather being deleted immediately.

* Added the `stash_flush_cache` hook, triggered when the entire cache for a given site is cleared.

## 2.5.6
**Released July 24, 2014**

Features
* Adds `{exp:stash:split_list}` tag for splitting lists by regular expressions.
* Adds `overwrite="yes|no"` parameter to `{exp:stash:set_list}`, which can be used when over-writing an existing list. Setting this parameter to `yes` will tell Stash to check that the new list has a non-empty value before trying to overwrite the old list of the same name.

Deprecated
* Removes variable regeneration logic - this will be moved to a Mustash plugin.

## 2.5.5
**Released July 15, 2014**

Bug fixes
* Fixed a bug where a single cached item could not be invalidated when using the `stash_invalidation_period` config option.

## 2.5.4
**Released July 14, 2014**

Features
* ExpressionEngine 2.9 compatibility
* New configuration options to fine-tune cache pruning / regeneration according to your website traffic (see [[Installing & upgrading]])
* New configuration option to enable `{if my_var IN(1|2|3)}...{/if}` style conditionals in Stash embeds
* All inserts and updates to saved Stash variables in a given template are now queued and processed as a batch to reduce database queries
* Query strings are now captured by tags that use the @URI pointer (e.g.`{exp:stash:cache}`). As a consequence, full-page Stash caching is now compatible with [Better Workflow](http://betterworkflow.electricputty.co.uk/) previews.
 
## 2.5.3
**Released April 9, 2014**

Bug fixes
* Fixed a bug with EE 2.8.x when using the `parse_conditionals="yes"` parameter.

## 2.5.2
**Released April 2, 2014**

Bug fixes
* Fixed behaviour of the `require_prefix=""` parameter for `{exp:stash:get_list}`. Now correctly recognises 'no' as a valid value.

## 2.5.1
**Released March 21, 2014**

Features
* ExpressionEngine 2.8.x compatibility
* Added `{exp:stash:finish}` tag for cleaning up the final template output and optionally disabling `{stash:nocache}` escaping. This can be useful if you want to re-use the same stash embeds or snippets in both cached and un-cached pages.
* Static list column tracking: track used list column values across multiple `{exp:stash:get_list}` tags with `track="column1|column2"` and filter other lists dynamically by tracked column values with `in="column1"` and `not_in="column2"` parameters.
* `Stash::get_list()` can now be called statically from your own add-ons.
* `Stash::flatten_list()` is a new method for preparing an array for saving as a stash list variable.

Bug fixes
* Form Action ID placeholders (AID) are now parsed prior to static caching
* `{stash:nocache}` pairs are now automatically namespaced to the parent Stash tag.

## 2.5.0
**Released Feb 21, 2014**

Features
* Added `{exp:stash:join_lists}` tag for creating unions of two or more lists.
* Added `compress` parameter for removing whitespace *between* html tags separated by linebreaks. Specifically for closing up space between elements when using [inline-block grids](http://css-tricks.com/fighting-the-space-between-inline-block-elements/), but compressing html also yields a small performance benefit. Can be used by all set/get Stash tags.

Bug fixes
* Added `prefix` as a permitted parameter for `{exp:stash:cache}` and `{exp:stash:parse}` tags.

## 2.4.9
**Released on Feb 12, 2014**

Features

* Added `unprefix=""` parameter that can be used to protect common variables like `no_results` and `count` used by tags wrapped by `{exp:stash:set}`, `{exp:stash:parse}` and `{exp:stash:cache}`. 
* The `prefix=""` parameter can now be used to specify an alternative string to 'stash' in `{stash:nocache}` pairs, e.g. `{my_prefix:nocache}`, so that escaped regions can be namespaced to their parent tag. 

Bug fixes

* Improvements to `{stash:nocache}` handling, that arose from this thread: http://devot-ee.com/add-ons/support/stash/viewthread/12439

Deprecated
* `no_results_prefix=""` for stash:set. Use `unprefix=""` instead.

## 2.4.8
**Released on Jan 16, 2014**

Features

* List_count() now supports the same filtering parameters as get_list.
* When using the `prefix="x"` parameter with get_list, only prefixed variables will now be parsed by default, unless `require_prefix="n"`
* Removed dependency on iconv for transliteration of embed file names to ascii, because it is unreliable across environments; now filenames must be alphanumeric, - or _
* {stash:nocache} now works *inside* snippets that are inside stash embeds, and this behaviour is recursive.

Bug fixes
* Fixed [#80](https://github.com/croxton/Stash/issues/80)

## 2.4.7
**Released on Nov 22, 2013**

Features

* Added `{exp:stash:extend}` tag for injecting stash embeds into variables and blocks.

## 2.4.6
**Released on Nov 6, 2013**

Features

* Added multi-sort capability to `{exp:stash:get_list}` (@gdmac)

## 2.4.5
**Released on Oct 24, 2013**

Bug fixes

* Fixed [#70](https://github.com/croxton/Stash/issues/70)
* Add more robust NULL value handling to set/get/append/prepend lists

## 2.4.4
**Released on Oct 18, 2013**

Features

* Added `parse="yes|no"` parameter for Stash embeds. This sets `parse_tags`, `parse_vars` and `parse_conditionals` in one go.

* Added `{exp:stash:is_empty}`

* DevDemon Updater compatibility

## 2.4.3
**Released on Oct 11, 2013**

Bug fixes

* Stash embeds with `process="start"` are now parsed by default.