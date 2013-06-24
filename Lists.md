Lists are single or multidimensional arrays of key/value pairs.

## One dimensional lists

    {exp:stash:set_list name="my_list"}
        {stash:item_title}My title{/stash:item_title}
        {stash:item_summary}Summary text{/stash:item_summary}
        {stash:item_copy}Bodycopy goes here{/stash:item_copy}
    {/exp:stash:set_list}

    {exp:stash:get name="my_list"}
        <h1>{item_title}</h1>
        {if item_summary}<p>{item_summary}</p>{/if}
        {item_copy}
    {/exp:stash:get_list}