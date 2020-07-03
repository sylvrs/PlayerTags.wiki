The plugin comes with an extensive amount of API for adding tags.

To initially hook into the plugin, use this method:
`$plugin = Server::getInstance()->getPluginManager()->getPlugin("PlayerTags")`

Accessing the tag factory is relatively simple as well. Simply use the method `$plugin->getTagFactory()`.

You can register a tag or a tag group using the TagFactory.

To register a tag, use the method `register`.
To register a tag group, use the method `registerGroup`.

***

From here, you can create individual tags or tag groups.

# Tags

Tags can easily be constructed, but take 2 parameters:

* The name - This is the name that is searched for in the tag configuration
* The callback - This is a function that takes in the player it's iterating on.


### ExternalPluginTag

There are also a subclass of this tag called ExternalPluginTag. This tag fits in between the name & the callback parameters and requires a Plugin instance to be passed. This is useful for any tags that rely on other plugins.

The callback provided in the constructor also passes the plugin that is provided into the constructor.

# Tag Groups

Tag groups are groups of tags and to create a tag group, you must create a class that extends TagGroup.

TagGroup::load is a needed method & must return an array. When registering the tag group, it'll call this function & register any tags returned from the load method.
