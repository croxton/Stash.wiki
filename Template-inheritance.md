Essentially this pattern allows you to extend parent view and viewModel templates with child templates loaded on the fly. Views contain block elements that contain default markup. 

### EE templates

about
   index.html
work
   index.html

### Stash templates
layouts
   page.html
viewmodels
   page_vm.html
   work_list_vm.html
partials
   work_list.html


### /stash_templates/viewmodels/page_vm.html
    {stash:embed context="layouts" name="{stash:_layout}"}

    {!-- capture entry data, default to 'welcome' entry --}
    {exp:channel:entries 
        channel="{stash:_channel}"
        status="{stash:_status}" 
        limit="1" 
        disable="member_data|pagination|categories"
        {if segment_2} require_entry="yes"{/if}
    }
        {if no_results}
            {redirect="site/404"}
        {/if}

        {!-- standard entry fields --}
        {exp:stash:set type="snippet"}
            {stash:pg_title}{title}{/exp:low_replace}{/stash:pg_title}
            {stash:pg_entry_id}{entry_id}{/stash:pg_entry_id}
            {stash:pg_url_title}{url_title}{/stash:pg_url_title}
        {/exp:stash:set}

        {!-- custom entry fields --}
        {exp:stash:set type="snippet"}
            {stash:pg_intro}{page_intro}{/stash:pg_intro}
            {stash:pg_body}{page_body}{/stash:pg_body}
        {/exp:stash:set}

        {!-- load a widget into the content area of our layout? --}
        {exp:switchee variable="{page_widget}" parse="inward"}
            {case value="#^S+#"}
                {!-- load the associated viewModel for the widget --}
                {exp:stash:embed 
                    context="viewmodels" 
                    name="{page_widget}_vm" 
                    process="inline" 
                    replace="yes"
                }
                {!-- load the layout for the widget --}
                {exp:stash:set name="pg_content"}{exp:stash:embed:partials:{page_widget}}{/exp:stash:set}
            {/case}
        {/exp:switchee}

    {/exp:channel:entries}

### /stash_templates/viewmodels/work_vm.html

{exp:switchee variable="{segment_3}" parse="inward"}

{!-- project listing --}
{case value=""}
{!-- generate a list of project work --}
{exp:stash:set_list 
    name="projects" 
    parse_tags="yes" 
    save="yes" 
    scope="site" 
    replace="no" 
    refresh="60"
}
    {exp:channel:entries 
        channel="projects"
        status="open" 
        disable="member_data|pagination|categories"
        dynamic="off"
    }
        {stash:quote_body}{quote_body}{/stash:quote_body}
        {stash:quote_source}{quote_source}{/stash:quote_source}
    {/exp:channel:entries}   
{/exp:stash:set_list}

### /stash_templates/layouts/page.html
<!DOCTYPE html>
<html>
    {sn_head}
    <body>   
        <h1>{pg_title}</h1>
        {if pg_intro}<p class="intro">{pg_intro}</p>{/if}
        <div class="bodycopy">
            {exp:stash:block name="pg_content"}
                {pg_body}
            {/exp:stash:block}
        </div>
        {sn_footer}
    </body>
</html>

### /stash_templates/partials/work.html