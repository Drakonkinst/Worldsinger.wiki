The presence of metal is extremely relevant for the Cosmere's magic systems, so a system to track nearby sources of metal is implemented in the mod for use in various mechanics such as [Spore Growths](https://github.com/Drakonkinst/Worldsinger/wiki/Aether-Spores#spore-growths).

This system tracks the metal content of different game elements such as items, blocks, worn armor, and entities. This tracks two separate qualities:

* The **amount** of metal present in this game element, which impacts how strongly it affects the world.
* Which **types** of metal are present (iron, steel, aluminum, etc.) which impacts its effects. It is possible to have multiple metal effects from the same game element; however, they all are treated as having the same amount of metal (it is impossible to say an item is 2/3rds steel and 1/3 iron, for example).

This limitation exists to simplify the process of defining metal content and broadening customization.

> ## Design Note
> 
> In Minecraft, we consider objects that are in an inventory (such as the player's inventory or a chest) to not exist physically. In Cosmere terms, they do not manifest in the Physical Realm, and would likely be stored in the Cognitive Realm. As such, we do not consider them in metal calculations as they are not physically present.
> 
> Similarly, held and dropped items only manifest **partially** in the Physical Realm. Just like a Lava Bucket item thrown into water does not create Obsidian, items do not affect the world in the same way as placed blocks and can be insulated from some of its effects. This is why holding a bucket of spores near silver does not kill the spores until they are placed. Held items do register as metal content to the entity holding them, but in a much more limited fashion.
> 
> Worn armor manifests to a greater degree compared to a held armor item, and thus contributes more metal content when worn.
>
> From a game design standpoint, this also greatly simplifies both areas of player frustration and technical challenges. This is why we do not need silver-lined chests to protect stored spores, and why you do not have to worry about a water bucket in your hotbar until you actually place it.

## Affecting Spore Growths

As an example of this system, sources of steel and iron exert forces on spore growths to repel or attract them, respectively. Players can manipulate these forces to produce desired results.

Blocks typically have the largest effect out of any game element, as they manifest fully in the Physical Realm. Placing a solid block of either metal greatly influences spore growths.

Worn armor can somewhat help influence spore growths, making Steel Armor slightly safer to wear as it influences spores to grow away from you. This is not an overpowering force, however, and it is still possible for fast-growing spores to override this influence to reach you.

Held items do the least to influence spore growths, but has some effect.

Iron Golems are powerful sources of iron, and are very susceptible to being targeted by spore growths. A useful tactic for dealing with these powerful golems!

## Compatibility

This metal content system is entirely data-driven, so new entries for game elements can be added via datapacks. This system will be expanded in the future to encompass more metals.

### Customizing Metal Amounts

* Add on to the `worldsinger:armor/metal_content` data table to modify worn armor metal values.
* Add on to the `worldsinger:block/metal_content` data table to modify metal values for placed blocks.
* Add on to the `worldsinger:entity/metal_content` data table to modify metal values for entities.
  * For example, Iron Golems are a significant source of iron!

All held items have exactly the same metal value, and this cannot be customized.

### Customizing Metal Types

Metal types of different game elements are determined by [tags](https://minecraft.wiki/w/Tag). The following tags are available across items, blocks, and entities:
  * `worldsinger:has_steel`
  * `worldsinger:has_iron`
  * `worldsinger:has_aluminum` (not available for items or entities)
  * `worldsinger:has_silver` (not available for items or entities)
