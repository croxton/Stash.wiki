## Template Partials
Inn a nutshell: you have one wrapper template that has containers in it, and then you fill in those containers later. The wrapper template doesn’t care what’s in the containers, and the containers don’t care about the wrapper.

### Resources
[Template partials using Stash](http://eeinsider.com/articles/template-partials-using-stash)    

## MVVM (Model-View ViewModel)
MVVM is a pattern designed to separate out the presentation of your data (e.g. the html markup) from the business and model logic that retrieves and formats the data (the template tags, conditionals, data formatting and so on). This decoupling of concerns has many advantages, such as the ability to easily change the presentation layer, to re-use layout templates, and to cache the captured data in a structured form and format it after retrieval from the cache.

### Resources
http://expressionengine.stackexchange.com/questions/1675/stash-embeds-trying-to-be-dry/1749#1749    
https://gist.github.com/croxton/3973821

## Template Inheritance
Essentially this pattern allows you to extend parent view and viewModel templates with child templates loaded on the fly. Views contain block elements that contain default markup. 

