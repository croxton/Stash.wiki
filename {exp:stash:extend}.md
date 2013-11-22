**Inject a Stash embed into a variable or block.**

Can be used as a single tag, passing parameters to the embed in the form `stash:param="value"`:

    {exp:stash:extend name="content" with="views:my_embed" stash:my_var="value"}

Or as a tag pair, appending a 4th tagpart to the tag:

    {exp:stash:extend:block name="content"}
        {stash:my_var}value{/stash:my_var}
    {/exp:stash:extend:block}