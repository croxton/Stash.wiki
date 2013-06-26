Stash embeds are template files that can be included at different points in the parse order of the host template: at the very start (before template parsing), inline (processed like a template tag), or at the end after normal template parsing has completed (post-processed). 

They can be nested, but unlike standard ExpressionEngine embeds you can use pre-parsing to assemble a single compiled cache of the rendered templates - which gives you all the benefits of encapsulation without the overhead.

Non-caching regions of your template code can be demarcated with `{stash:nocache}{/stash:nocache}` tag pairs so that parts of the compiled template remain dynamic.

Stash embeds can optionally be cached to a static file, for when performance is critical.

### Basic syntax

	{!-- Stash template file at /path/to/stash_templates/test.html --}
	{stash:embed name="test"}
	
	{!-- ...or using the shortcut syntax --}
	{stash:embed:test}
	
	{!-- Stash template file at /path/to/stash_templates/foo/bar.html --}
	{stash:embed name="foo:bar" process="start" stash:my_var="value"}
	
	{!-- could also be written as... --}
	{stash:embed context="foo" name="bar" process="start" stash:my_var="value"}
	
	{!-- ...or using the shortcut syntax --}
	{stash:embed:foo:bar process="start" stash:my_var="value"}
