Works the same as [[{exp:stash:set}]], except the value is passed as a parameter. This can be useful for when you need to use a plugin as a tag parameter (always use with parse="inward"). For example:

	{exp:stash:set_value name="title" value="{exp:another:tag}" type="snippet" parse="inward"}

In this case `{title}` would be set to the parsed value of `{exp:another:tag}`

## Parameters

Accepts the same parameters as [[{exp:stash:set}]]