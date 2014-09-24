Join lists that share the same columns. Lists are _appended_ to each other in the order supplied by the `lists` parameter.

## Parameters

### name = [ _string_ ]
The name of the combined list.

### lists = [ list1,list2,list3[,...] ]
A comma-delimited list of the lists you want to join together. The joined lists should share at least some of the same column names. Subsequent sorting/filtering operations on the combined list will only work reliably on the column names shared by all of the original lists.

## Example

	{exp:stash:join_lists 
		name="my_combined_list"
		lists="list_1,list_2,list3"
	}