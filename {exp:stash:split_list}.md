Split off part of a list where a given column matches a regular expression.

## Parameters

### name = [ _string_ ]
The name of the new list

### list = [ _string_ ]
The name of the original list

### match = [ _#regex#_ ]
Match a column in the list against a regular expression. Only rows in the list that match will be appended to the list. 

### against = [ list column ]
The list column to match against.

## Example

	{exp:stash:split_list 
                name="featured_items"
                list="items"
                match="#^featured$#"
                against="category"
	}
