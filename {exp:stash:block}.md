Retrieve a variable value. If the variable has no value, the enclosed tagdata is returned.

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
            	{exp:structure:nav start_from="/{segment_1}"}
            	{exp:stash:sidebar}
        	</div>
    	</div>
	{/exp:stash:block}

## Parameters

Accepts the same parameters as [[{exp:stash:get}]]
