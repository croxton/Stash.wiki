Stash allows you to capture text and snippets of code for reuse throughout your templates.

Variables can be set dynamically from the GET or POST superglobals and can optionally be cached for persistence across pages. You can even create snippets dynamically, and these will work just like EE’s snippets.

_Variables that you create are available to templates embedded below the level at which you are using the tag, or later in the parse order of the current template._

##Basic syntax

        {!-- set a variable --}
        {exp:stash:set name="foo"}bar{/exp:stash:set}

        {!-- get a variable (prints "bar") --}
        {exp:stash:get name="foo"}


##Basic concepts 

###Type

Stash can store variables in two different places. These are specified by the `type=""` parameter

#### 'variable'
A variable is stored in the Stash session, and can be retrieved using `{exp:stash:get name="my_var"}` or `{exp:stash:my_var}`

#### 'snippet'
A 'snippet' works just like snippets in ExpressionEngine, and can be used in the same way, e.g. `{my_var}`. When using snippets it is possible to overwrite existing EE global variables in the current request. Note that EE snippets can also be retrieved using `{exp:stash:get name="a_snippet" type="snippet"}`


###context