Returns 0 or 1 depending on whether a variable is empty or not. Useful for conditionals.

	{if {exp:stash:not_empty name="my_variable" type="snippet"}}
		{my_variable}								
	{/if}

## Parameters

Accepts the same parameters as [[{exp:stash:get}]]