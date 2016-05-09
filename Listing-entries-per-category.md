http://devot-ee.com/add-ons/support/stash/viewthread/4021

	{exp:channel:entries channel="news" dynamic="no" disable="member_data|pagination|category_fields"}
	    {categories}
	        {exp:stash:append_list name="blog" context="{category_id}"}
		     {stash:this_title}{title}{/stash:this_title}
		     {stash:this_body}{news_body}{/stash:this_body}
	        {/exp:stash:append_list}
	    {/categories}
	{/exp:channel:entries}

	{exp:channel:categories channel="blog" style="linear" disable="category_fields" show_empty="no"}
	    <h2>{category_name}</h2>
	    <ul>
		 <li>
		     {exp:stash:get_list name="news" context="{category_id}"}
		     <h2>{this_title}</h2>
		     <p>{this_body}</p>
		     {/exp:stash:get_list}
		 </li>
	     </ul>
	{/exp:channel:categories} 