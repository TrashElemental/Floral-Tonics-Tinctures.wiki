JEI is highly suggested to view recipes for this mod.

## Herbalism
**Floral Tonics and Tinctures** adds a new type of crafting station, called the **Herbalism Table**. With this table, you will be able to craft early-game forms of potions without having to visit the Nether. These potions, called **Tonics** and **Tinctures**, typically have half the duration of their potion counterpart, but can be stacked up to three in your inventory. 

![Recipe for the Herbalism Table](https://cdn.modrinth.com/data/7UWAenJN/images/01bdc7c15325dca3fe7296530e3201024d7cd683.png)

![Recipe for the Herbalism Kit](https://cdn.modrinth.com/data/7UWAenJN/images/f40d500334de7fc7994eb001d32729d61163f5ef.png)

To craft Tonics and Tinctures, you'll need flowers and other natural items. For most potion effects, the recipe uses the flower that will give the effect in a Suspicious Stew, with ones that give Saturation being changed to give another effect. In addition to a flower, each Tonic or Tincture will require a bottle and one additional ingredient. For Tonics (positive effects,) you'll need **sugar**. For Tinctures (negative effects,) you'll need **spider eye**.

![Recipes for positive effects (tonics) require sugar as an additional ingredient.](https://cdn.modrinth.com/data/7UWAenJN/images/2e23e33eaaab622f4ce45af74d0dcfb5645a1e86.png)

![Recipes for negative effects (tinctures) require spider eye as an additional ingredient.](https://cdn.modrinth.com/data/7UWAenJN/images/5178281379fd0b6a1a6ce5f7f895b73201544d57.png)

After you gather enough resources, you'll also be able to craft a portable version of the Herbalism Table, to craft your Tonics and Tinctures on the go. The Herbalism Kit can store ingredients, bottles, and crafted Tonics and Tinctures, so your inventory won't get cluttered. 

## Tipped Arrows
Tonics and Tinctures are great on their own, but they also have another use, which will help to keep them relevant even after the player reaches the Nether; they can be used to craft **tipped arrows**. With a Tonic or Tincture, and four regular arrows in a crafting grid, you can create tipped arrows of the corresponding effect. This will require more resources than the traditional crafting, however, since you can only make four tipped arrows at a time with one Tonic or Tincture, rather than the eight that you can make with a Lingering Potion.

![The crafting recipe for tipped arrows requires one of most any tonic or tincture and four arrows. This is a shapeless recipe.](https://cdn.modrinth.com/data/7UWAenJN/images/8c75dfed44730e69720c64ba36274cd942935f37.png)

## Other Features
### New Foliage
This mod adds new flowers and foliage which will naturally generate in your world.

* Fire Lilies can be found in savannas and sparse jungles.
* Heather can be found in taigas, meadows, and cold biomes.
* Milkweed can be found in swamps.
* Moly can be found rarely in high altitude biomes like hills and mountains.
* Midas' Fingers can be found in Crimson and Warped Forests. Beware, don't let piglins see you break them!
* Lavadrops can be found in Nether Wastes and Basalt Deltas.
* Stella can be found growing in the End.

### New Effects
This mod adds several new potion effects. These are only obtainable by drinking their corresponding tonic or using commands. See the wiki page for more information on them.

* Prickly - This effect will deal a half-heart of damage whenever the affected entity attacked by another entity.
* Purifying - This effect will have any negative potion effects cleansed from the affected entity, and they can attack or interact with any other entity to remove any potion effects it has. For tamed entities, you will only remove negative effects.  
* Fiery - This effect will ignite entities that the affected entity attacks, and cook items held in their hands.
* Frosty - This effect will freeze entities and water the affected entity attacks or walk near.
* Magic Resistance - This effect will make players immune to magic damage, and allow them to dispel vexes.
* Floral Scent - This effect will pacify entities until they attack or are attacked.
* Gold Rush - This effect greatly empowers gold tools and armor, making them more effective and slowing their durability loss.
* Volatility - This effect causes a powerful explosion when it expires. 
* Wayfaring - This effect causes a trail of glowing golden leaves to trail affected entities, lasting for a very long time and allowing them to retrace their steps.

### New Enchantments 
Two new enchantments are added by this mod: Floral Gift, and Alchemized. These can be obtained through the enchanting table.
* A weapon enchanted with Floral Gift causes slain entities to have a chance to drop an herbalism ingredient upon its death.
* A helmet enchanted with Alchemized has a chance to give you a random positive potion effect when you are hit, choosing from a list of five available effects.

### Added Recipes
This mod also adds potions and crafting recipes for some effects that are currently unobtainable (or have uncraftable potions) in vanilla Minecraft. These effects can be crafted into their Splash, Lingering, and Tipped Arrow variants. The following are included:

* Blindness (Brewed using a Sculk block)
* Decay (The potion name for the Wither effect, taken from the unobtainable version in Bedrock. Brewed using a Wither Skeleton Skull.)
* Nausea (Brewed using a Warped Wart Block)
* Levitation (Brewed using a Chorus Flower)
* Haste (Brewed using a Golden Apple)
* Dolphin's Grace (Brewed using a Nautilus Shell)
* Luck (Brewed using a Four-Leaf Clover, which can be found rarely by breaking clover patches.)

### Mod Compatibility
Depending on which mods you have installed, you may be able to craft additional Tonics and Tinctures. Check the Floral Tonics Compat creative tab for a full list, and use JEI to get the recipe. Effects are available for the following mods:

* Ars Nouveau
* Alex's Mobs and Alex's Caves
* The Bumblezone
* [Let's Do] Brewery and [Let's Do] Herbal Brews
* TeamAbnormals' Neapolitan and Upgrade Aquatic
* Vampirism
* Occultism
* Born in Chaos
* Botania
* Hexalia
* Warriors of Past Epoch


## Add your own Tonics & Tinctures

This mod supports adding your own custom recipes for modded effects. To do this, add a json file containing a recipe like this into your mod's data folder, under floral_tonics_and_tinctures/recipes. There's also a version of this that lets you plug in a potion instead.
    

### 1.20.1

    {
      "type": "floral_tonics_and_tinctures:herbalism",
    
      "additive": {
        "item": "minecraft:sugar" <- This needs to be either sugar or spider eye. Typically, positive effects use sugar, and negative effects use Spider Eye, but it's not necessary for that to be the case, as long as the ingredient is sugar or spider eye.
      },
    
      "bottle": {
        "item": "minecraft:glass_bottle"
      },
    
      "ingredient": {
        "item": "modname:moditem"
      },
    
      "result": {
        "item": "floral_tonics_and_tinctures:tonic",
    
        "effects": [
          {
            "id": "modname:modeffect",
            "duration": 3600, <- This is in ticks, not seconds. There are 20 ticks to one second. 
          }
        ]
      }
    }

### 1.21
     {
       "type": "floral_tonics_and_tinctures:herbalism",
       "additive": {
          "item": "minecraft:sugar"
       },
       "bottle": {
         "item": "minecraft:glass_bottle"
       },
       "ingredient": {
         "item": "minecraft:oxeye_daisy"
       },
       "result": {
         "components": {
           "minecraft:potion_contents": {
             "potion": "minecraft:regeneration"
           }
         },
         "count": 1,
         "id": "floral_tonics_and_tinctures:tonic"
       }
      }

Lastly, if you want to add any ingredients to be able to be carried in the Herbalism Kit, make sure to add them to the floral_tonics_and_tinctures:herbalism_gui_allowed or herbalism_ingredients tag.


### Config
This mod has the following Config Options:

* Tonic Duration - By default, tonics have half the duration of their potion counterparts (if they indeed have one). Turning this option to 'false' will make it so they have the same duration as their potion counterpart.
* Consume tonics quickly - Turning this to 'true' will allow you to consume tonics quickly, like sweet berries.
* Tonic stack size - By default, tonics can be stacked to 3. Changing this will allow you to stack them as high as 64 or as low as 1.


### Feature Removal
If Floral Tonics and Tinctures is currently using an effect or item from your mod, and you would like me to remove it, just let me know, and I'll take it out as soon as possible. 