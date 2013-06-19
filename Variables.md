Stash allows you to capture text and snippets of code for reuse throughout your templates.

Variables can be set dynamically from the GET or POST superglobals and can optionally be cached for persistence across pages. You can even create snippets dynamically, and these will work just like EE’s snippets.

_Variables that you create are available to templates embedded below the level at which you are using the tag, or later in the parse order of the current template._

##Basic set/get syntax

    {!-- set a variable --}
    {exp:stash:set name="foo"}bar{/exp:stash:set}

    {!-- get a variable (prints "bar") --}
    {exp:stash:get name="foo"}
