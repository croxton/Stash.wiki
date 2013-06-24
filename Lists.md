Lists are single or multidimensional arrays of key/value pairs. Lists can be sorted, randomized, paginated, split into fractions, cached and filtered in various useful ways.

## One dimensional lists

A single row of key/value pairs.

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

## Two-dimensional lists

Multiple rows of key/value pairs.

    {exp:stash:set_list name="my_list" parse_tags="yes" parse_depth="2"}
        {exp:channel:entries channel="clients" limit="5"}
            {stash:item_title}{title}{/stash:entry_title}
            {stash:item_summary}{summary}{/stash:item_summary}
            {stash:item_copy}{copy}{/stash:item_copy}
        {/exp:channel:entries}  
    {/exp:stash:set_list}

    {exp:stash:get name="my_list"}
        <div class="row-{count}">
            <h1>{item_title} (item {count} of {absolute_count})</h1>
            {if item_summary}<p>{item_summary}</p>{/if}
            {item_copy}
        </div>
    {/exp:stash:get_list}