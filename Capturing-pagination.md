Capture your entries and pagination data like this:

    {exp:channel:entries}
        {exp:stash:append_list name="my_entries"}
            {stash:title}{title}{/stash:title}
            {stash:url_title}{url_title}{/stash:url}
        {/exp:stash:append_list}

        {paginate}
            {exp:stash:set_list name="pagination"}

                {stash:current_page}{current_page}{/stash:current_page}
                {stash:total_pages}{total_pages}{/stash:total_pages}
					
                {pagination_links}
                    {first_page}{stash:first_page}{pagination_url}{/stash:first_page}{/first_page}
                    {previous_page}{stash:previous_page}{pagination_url}{/stash:previous_page}{/previous_page}
                    {next_page}{stash:next_page}{pagination_url}{/stash:next_page}{/next_page}
                    {last_page}{stash:last_page}{pagination_url}{/stash:last_page}{/last_page}
                {/pagination_links}

            {/exp:stash:set_list}
        {/paginate}

    {/exp:channel:entries}

    Use it like this:

    <ul>
    {exp:stash:get_list name="my_entries"}
    <li>
        <a href="{url_title}" class="grid-inner">{title}</a>
    </li>
    {/exp:stash:get_list}
    </ul>

    {exp:stash:get_list name="pagination" limit="1"}
    <ul class="pagination pagination--footer">
        <li class="pagination-page">Page {current_page} of {total_pages}</li>
        {if previous_page}<li class="pagination-prev"><a href="{previous_page}">Prev</a></li>{/if}
        {if next_page}<li class="pagination-next"><a href="{next_page}">Next</a></li>{/if}
    </ul> 
    {/exp:stash:get_list}