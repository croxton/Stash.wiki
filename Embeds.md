Stash embeds are template files that can be included at different points in the parse order of the host template: at the very start (before template parsing), inline (processed like a template tag), or at the end after normal template parsing has completed (post-processed). 

They can be nested, but unlike standard ExpressionEngine embeds you can use pre-parsing to create a single compiled cache of the assembled and rendered templates - which gives you the benefits of encapsulation without the overhead.

Non-caching regions of your template files can be demarcated with `{stash:nocache}{/stash:nocache}` tag pairs so that parts of the compiled template remain dynamic.

Stash embeds can optionally be cached to a static file, for when performance is critical.