Let's say you want to **exclude** any list row where the `url_title` field is the same as `{segment_2}`. Use a negative lookahead expression:

      {exp:stash:get_list name="news_items"
            match="#^(?!{segment_2}$).*$#"
            against="url_title"
            scope="site"}
            {title}
      {/exp:stash:get_list} 