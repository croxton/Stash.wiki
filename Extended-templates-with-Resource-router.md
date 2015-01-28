### Resource Router

Rather than rely on Switchee or native conditionals for routing logic in your templates, Resource Router by @_rsan is a great way to organise routing in one place and keep your templates simple. Here's an example that will route requests to article/[entry url title] to an .article.html template.

https://github.com/rsanchez/resource_router

    $env_config['resource_router'] = array(
    	'articles/(:url_title)' => function($router, $url_title) {
    		if ($url_title->isValidUrlTitle()) {
    			$router->setTemplate('resources/.article');
    		} else {
    			$router->set404();
    		}
    	},
    );


### EE templates

    articles
       index.html (used to list articles)
       .article.html (used to display a single article)

### Stash templates

    views
       base.html
       article.html
       article_list.html




  
