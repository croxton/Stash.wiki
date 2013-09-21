### What to cache
**Global fragments:** rendered partials, such as navigational elements, footers, sidebars and other	reusable, globally visible page elements (scope="site").

**Addressable pages:** the unique output of individual pages in your site, where the URI alone is sufficient to generate all possible interaction states ("URI addressibility").

### Don't cache
**Non-global fragments**: Partials that generate output that is specific to the URI or user.

**Non-addressable pages**: where the URI of a page alone is not sufficent to determine it's interaction state. E.g. forms that POST data, shopping carts, 404 pages.