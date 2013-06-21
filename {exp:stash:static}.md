Cache an entire page to a static file. Simply place this tag anywhere in your template.

    {exp:stash:static}

## Parameters

### name = [ _string_ ]
The name of your cached variable (optional).

### context = [ _string_ ]
Define a context for your cached variable (optional). This is essentially a prefix for the name. Use to 'tag' your variables, in order to use as a target for cache-breaking.