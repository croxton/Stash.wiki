Replace {image_n} tags in a content field when capturing multiple entries as a list:

    {exp:stash:set_list name="bloglist" parse_tags="yes" parse_depth="2"}
        {exp:channel:entries channel="blog" limit="5"}

            {stash:item_title}{title}{/stash:item_title}
            {stash:item_entry_id}{entry_id}{/stash:item_entry_id}

            {blog_images}
                {exp:stash:set name="image_{row_count}" type="snippet"}
                    <img src="{image_file:url}">
                {/exp:stash:set}
            {/blog_images}
            {exp:stash:parse parse_vars="yes"}
                {stash:item_body}{blog_body}{/stash:item_body}
            {/exp:stash:parse}

        {/exp:channel:entries}  
    {/exp:stash:set_list}