Cache an entire page, or an arbitrary region of a template.

    {exp:stash:cache}
    ...
    {/exp:stash:cache}

## Parameters
### name = [ _string_ ]
The name of your cached variable (optional).

### context = [ _string_ ]
If you want to assign the cached variable to a context, add it here. 

### bundle = [ _string_ ]
The bundle to assign the cached variable to (optional, default is 'template').

### refresh = [ _int_ ]
The number of minutes to store the cached variable (optional, default is 0 - never)

### replace = [ yes | no ]                
Do you want the cached variable to be overwritten if it already exists? (optional, default is 'no')

### parse_depth = [ _int_ ]
How many passes of the template to make by the parser? (optional, default is 4)

### process = [ start | inline | end | static ]
When in the parse order of your EE template do you want the embed to be included (default='end').

#### `process="start"`
Embed the template before any other variables and tags in your template are parsed (similar to an EE snippet).

#### `process="inline"`
Embed the template in the natural parse order of the template.

#### `process="end"`
Embed the template at the end of template parsing after other tags and variables have been parsed (like a standard EE embed).

#### `process="static"`
Cache the template as a static file. Note that this only makes sense if the stash embed is the **only** tag in the template, since the static cache file will contain only the rendered output of the embed.

### priority = [ _int_ ]
Determines the order in which the template is parsed when using process="end". Lower numbers are parsed first (default="0").

### parse_stage = [ set | get | both ]
When to parse the template: parse and cached, or cache then parsed on retrieval, or do both (default="get").

#### `parse_stage="set"`
Parse the template the first time it is read from the file, and cache the rendered result. Subsequent retrievals will return the cached template from the database and not the original template file (unless replace="yes" or stash_file_sync = true).

#### `parse_stage="get"`
Read the template file and cache it to the database. When output to the template on the first and subsequent retrievals the template will be parsed. This is similar to how EE templates work.

#### `parse_stage="both"`
Parse the template before caching AND after it is retrieved. This can be very useful when enclosing regions of your template with `{stash:nocache}{/stash:nocache}`. On SET the template code inside {stash:nocache} will not be parsed, but everything else will. On GET it will be parsed. This provides a way to partially cache some of your template code while leaving other areas dynamic.

