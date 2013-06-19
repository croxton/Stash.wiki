Stash allows you to capture text and snippets of code for reuse throughout your templates.

Variables can be set dynamically from the GET or POST superglobals and can optionally be cached for persistence across pages. You can even create snippets dynamically, and these will work just like EE’s snippets.

_Variables that you create are available to templates embedded below the level at which you are using the tag, or later in the parse order of the current template._

##Basic syntax

        {!-- set a variable --}
        {exp:stash:set name="foo"}bar{/exp:stash:set}

        {!-- get a variable (prints "bar") --}
        {exp:stash:get name="foo"}


##Core concepts

###Type

Stash can store variables in two different places:

#### type="variable"
A variable is stored in the Stash session, and can be retrieved using `{exp:stash:get name="my_var"}` or `{exp:stash:my_var}`

#### type="snippet"
A 'snippet' works just like snippets in ExpressionEngine, and can be used in the same way, e.g. `{my_var}`. When using snippets it is possible to overwrite existing EE global variables in the current request. Note that EE snippets can also be retrieved using `{exp:stash:get name="a_snippet" type="snippet"}`

###Scope
Scope refers to the visibility of a variable. An instance of the variable can be set for the current page only, for the current user, or globally for everyone that visits your site.

#### scope="local"
A 'local' variable exists in memory for the duration of the current HTTP request, and expires once the page has been rendered. It cannot be saved to the database.

#### scope="user"
A 'user' variable behaves like a local variable but can optionally be saved to the database for persistence across page loads (with `save="yes"`). When saved, the variable is linked to the user's session id, and so it's content is only visible to that user. While a user-scoped variable can be set to expire after an arbitrary time period (with `refresh=""`), by default it will expire anyway once the users' session has ended. For persistence of user-scoped variables beyond the user's current browser session set the 'stash_cookie_expire' configuration setting to the desired number of seconds.

Use for pagination, search queries, or chunks of personalised content that you need to persist across pages. 

#### scope="site"
A 'site' variable is set only once until it expires, and is visible to ALL site visitors. Use for caching common parts of your template.

###Context
Use contexts to namespace related groups of variables and help organise your code. Contexts may be environmental (for example, the page uri or entry_id), arbitrary ('my_context'), or a **pointer**. Pointers are _references_ to a predefined namespace:

#### context="@"
Points to the current static context set by the `{exp:stash:context name="my_context"}` tag.

#### context="@URI"
Points to the full URI of the current page.

### Bundle
Bundles are categories for variables. There are three default bundles: _default_, _template_ and _static_, and you are able to create your own simply by specifying a name with the `bundle=""` parameter.

#### bundle="default"
This is the default place for all variables and lists that you create in your templates using the set/get syntax.

#### bundle="template"
This is the default bundle for all stash templates embedded with the `{stash:embed}` tag.

#### bundle="static"
This is the default bundle for all variables captured by the `{exp:stash:static}` tag.

