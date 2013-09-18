Returns 0 or 1 depending on whether a variable is empty or not. Useful for conditionals.

	{if {exp:stash:not_empty name="my_variable"}}
		{my_variable}								
	{/if}


	Check *any* string or variable is not empty:
	{if {exp:stash:not_empty:string}{my_string}{/exp:stash:not_empty:string}}
		Yes! {my_string} is not empty
	{/if}

## Parameters

Accepts the same parameters as [[{exp:stash:get}]]