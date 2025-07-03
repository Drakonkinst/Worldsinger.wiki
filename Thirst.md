**Thirst** is a resource system similar to hunger, which is replenished by drinking water or eating hydrated foods. It naturally drains to a certain extent based on player activity, but will never have negative effects when naturally dehydrated. It can also be used as a resource for various Cosmere magic systems, which can drain it further and cause harmful effects.

## Mechanics

The player's thirst meter is located above their hunger meter, consisting of 10 droplets. This meter is not always visible, and only shows up in certain scenarios:

* When using magic that consumes water, such as a bond with a [[Midnight Creature]]
* When thirst is critically low

### Dehydration

Like hunger, thirst drains over time. However, there is no saturation value for thirst, which means it decays at a steady rate slightly faster than hunger. Thirst stops draining naturally at **6 droplets**, where they will suffer no ill effects. Using thirst for magical means, or eating dehydrating foods, can cause Thirst to drop below this value.

When below **3 droplets**, the effects of dehydration start to appear. The player receives Mining Fatigue I and Weakness I while dehydrated. At 0 thirst the player begins to take damage similar to if they were starving. This reduces the player's health to a certain amount based on difficulty level (10 health on Normal, 1 health on Medium, lethal on Hard).

### Replenishing Thirst

Thirst is fully replenished when drinking a water bottle, water-based potion (vanilla potions count, but not bottles of spores), and other significant sources of liquid like Milk Buckets.

In addition, some foods have water content that naturally replenishes thirst. Magical foods like Golden Apples also replenish twice the thirst of their normal variants.

Some foods are salty or poisonous, and will increase thirst (depleting droplets) when eaten. In addition, some foods apply the Thirst status effect which causes thirst to drain more quickly, similar to the Hunger status effect.

* Spider Eyes and Pufferfish always apply the Thirst status effect when eaten.
* Poisonous Potato and Rotten Flesh have a 20% chance to apply the Thirst status effect when eaten.

Some food can be combined with Salt to become Salted Food. Salted food is more nutritious, but will drain 1 additional thirst.

### Consumables that Affect Thirst

| Consumable             | Droplets Replenished |
| ---------------------- | -------------------- |
| Water Bottle           | 10                   |
| Potion                 | 10                   |
| Milk Bucket            | 10                   |
| Enchanted Golden Apple | 8                    |
| Mushroom Stew          | 6                    |
| Suspicious Stew        | 6                    |
| Rabbit Stew            | 6                    |
| Golden Apple           | 4                    |
| Honey Bottle           | 3                    |
| Golden Carrot          | 3                    |
| Apple                  | 2                    |
| Carrot                 | 1.5                  |
| Melon Slice            | 1                    |
| Baked Potato           | 1                    |
| Chorus Fruit           | 1                    |
| Sweet Berries          | 0.5                  |
| Glow Berries           | 0.5                  |
| Potato                 | 0.5                  |
| Raw Meat               | 0.5                  |
| Cooked Meat            | 0.5                  |
| Dried Kelp             | -0.5                 |
| Rotten Flesh           | -1                   |
| Spider Eye             | -1                   |
| Poisonous Potato       | -1                   |
| Salt                   | -2                   |

> ## Design Notes
>
> Most Thirst mods exist to provide additional survival challenge, which can become annoying to players who do not another seemingly redundant meter to manage. Unlike other Thirst mods, this Thirst system is not designed to add any extra difficulty, challenge, or realism to the game.
>
> However, several magic systems in the Cosmere including Aethers and Sand Mastery rely on water to fuel their magic. Therefore, this system is designed to be as **unobtrusive** and **non-annoying** as possible: outside of these magic systems, players should never need to interact with the Thirst system (or even be aware of it).
>
> Options may be added in the future to determine when the Thirst meter is visible, as it may be helpful to check on occasion. In addition, we may provide the option in the future to toggle off this system in favor of another mod's Thirst system (for players who do want the challenge), and allow other Thirst mods to be used as fuel for water-based magics.