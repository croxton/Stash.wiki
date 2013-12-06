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
