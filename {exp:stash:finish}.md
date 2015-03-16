This tag can be used to perform transformations on the final output of a page, from removing unparsed `{stash:nocache}` tags to minifying HTML. Use the tag anywhere in your root (top-level) template.

    {exp:stash:finish nocache="no" compress="yes"}


## Parameters

### nocache = [yes | no]

Set to `nocache="no"` to *disable* nocache escaping and remove un-parsed `{stash:nocache}` markers, including any prefixed nocache markers (optional, default 'yes').

### compress = [ yes | no ]
Remove whitespace from the final output (optional, default is 'no').

### trim = [ yes | no ]
Remove leading / trailing whitespace and line breaks from the output (optional, default is 'no').

### strip_tags = [ yes | no ]
Strip HTML tags from the output (optional, default is 'no').

### strip_vars = [ var1 | var2 | var3 ]
A pipe delimited list of variables to remove from output (optional, default is NULL).

### strip_curly_braces = [ yes | no ]
Strip curly braces ( { and } ) from the returned variable? (optional, default is 'no').

### backspace = [ _int_ ]
Remove an arbitrary number of characters from the end of the returned string.

### filter = [#(regex capture group)#]
Return only part of the string designated by the first capture group in a regular expression (optional)

	{!-- strip a trailing pipe character --}
	{exp:stash:get name="title" filter="#^(.*)\|$#"}





