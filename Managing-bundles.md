The bundles screen allows you to search, filter, create, edit and delete Stash [bundles](Terminology#bundle) (variable categories), and clear all variables assigned to a specific bundle.

![](https://raw.github.com/wiki/croxton/Stash/images/bundles.png)

Stash has three default bundles which are non-editable, these are identified with a lock icon.

### Creating / editing a bundle

Create your own bundles to help organise your variables and provide a target for cache-breaking rules. Use a unique name for custom bundles that you can reference in your template tags with the `bundle="my_bundle"` parameter.

![](https://raw.github.com/wiki/croxton/Stash/images/add_bundle.png)

### Multiple Site Manager
Bundles are NOT site-specific, so if you are using the [Multiple Site Manager]( http://ellislab.com/expressionengine/user-guide/cp/sites/) the bundles you create will be available to every site. Variables assigned to bundles ARE site-specific, and when you clear variables in a bundle they are cleared for the current site only.