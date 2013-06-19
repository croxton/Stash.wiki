http://devot-ee.com/add-ons/support/stash/viewthread/4021

	{exp:channel:entries channel="news" dynamic="no" disable="member_data|pagination|category_fields"}
		 {categories}
		  {exp:stash:append_list name="news_{category_id}"}
		   {stash:item_title}{title}{/stash:item_title}
		   {stash:item_body}{news_body}{/stash:item_body}
		  {/exp:stash:append_list}
		 {/categories}
	{/exp:channel:entries}

	{exp:channel:categories channel="news" style="linear" disable="category_fields" show_empty="no"}
		 <h2>{category_name}</h2>
		 {exp:stash:get_list name="news_{category_id}"}
		 {if item_title}{item_title}{/if}
		 {/exp:stash:get_list}
	{/exp:channel:categories} 