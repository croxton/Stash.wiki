Retrieve a variable value. If the variable has no value, the tagdata enclosed by the tag is returned.

	{exp:stash:block name="my_var"}Fallback value{/exp:stash:block}

	{!-- Blocks can also be nested, by appending a unique 4th tagpart to nested tags --}
	{exp:stash:block name="page_content"}
    	<div class="content">
        	<div class="body" role="main">
            	{exp:stash:block:nested name="page_body"}
                	<h1 class="entry-title">{exp:stash:title}</h1>
                	{exp:stash:body}
            	{/exp:stash:block:nested}
        	</div>
        	<div class="sidebar">
                {exp:stash:sidebar}
        	</div>
    	</div>
	{/exp:stash:block}

Tagparts can optionally be used in place of the name and context parameters for a more concise syntax. For example this creates a variable with the context 'block' and the name 'page_content'.

	{exp:stash:block:page_content}
    	...
	{/exp:stash:block:page_content}

## Parameters

Accepts the same parameters as [[{exp:stash:get}]]