# BetterCooking

A Paper plugin that adds a cooking station with a timing minigame. Players put
ingredients and fuel into the station, press Cook, and stop a moving needle on a
bar. Where the needle stops decides whether they get the perfect, good or burnt
result. Ingredients and results can be vanilla items or Nexo custom items.

## Requirements

- Paper 1.21.1 or a compatible 1.21.x server (`api-version: 1.21`). The plugin
  uses Paper-only API (Adventure components, `AsyncChatEvent`), so it does not
  run on plain Spigot.
- Java 21.
- [Nexo](https://nexomc.com) is optional. It is only needed for `nexo:` station
  blocks, ingredients or results.

## How it works

1. Place the station block (a Smoker by default) and put any pressure plate on
   top of it. Without a pressure plate the block behaves as its vanilla self.
2. Right-click the block to open the station. Only one player can use a station
   at a time.
3. Put ingredients in the five ingredient slots and fuel in the fuel slot. Slot
   order does not matter. When the items match a recipe, the recipe is shown and
   the Cook button turns green.
4. Click Cook. A needle moves back and forth along the bar. Click Cook again to
   stop it:
   - centre slot: perfect result
   - within the recipe's `good-zone` of the centre: good result
   - anywhere else: failed (burnt) result
5. Collect the result from the output slots. Anything that does not fit is
   dropped at the player's feet.

Stacks cook in batches. If a recipe needs 1 beef and the slot holds 5, one cook
produces 5 results, limited by the fuel available. Fuel works like a furnace:
each ingredient item consumed costs one unit, and coal gives 8 units.

Station contents (ingredients, fuel, stored fuel units and uncollected output)
are saved to `plugins/BetterCooking/stations.yml` and survive restarts. Breaking
a station drops its contents. A station cannot be broken while someone has it
open.

Cooked items can carry a potion effect, which is applied when the item is eaten.

## Commands and permissions

| Command | Description |
| --- | --- |
| `/cooking add <recipe-id>` | Open the recipe editor for a new recipe. Words after `add` are joined with `_` to form the id. |
| `/cooking change <recipe-id>` | Open the editor pre-filled with an existing recipe. |
| `/cooking cancel` | Discard the recipe currently being edited. |

All commands require `bettercooking.admin` (default: op). Using a station needs
no permission.

### Recipe editor

The editor is a chest GUI with:

- five ingredient slots: put in the items and amounts the recipe needs
- an output slot and a quality toggle: set a separate result item for perfect,
  good and failed
- needle speed: ticks between needle steps (lower is harder)
- effect: left-click to choose a potion effect, shift-click to change its level,
  right-click to change its duration
- Set Name and Set Lore: close the GUI and read the text from chat (`&` colour
  codes work; type `done` to finish lore or `clear` to remove it)
- Save, which writes the recipe to `recipes.yml` and reloads recipes

## Configuration

`config.yml`:

| Key | Default | Meaning |
| --- | --- | --- |
| `debug` | `false` | Log every click in the station GUI. |
| `cooking-station.block-id` | `SMOKER` | Station block: a material name, or `nexo:<block_id>`. |
| `fuel.items` | coal 8, charcoal 8, coal block 80, blaze rod 12 | Material name to fuel units per item. |
| `sounds.perfect` / `good` / `failed` | see file | Bukkit `Sound` names played after a cook. |
| `messages.*` | see file | Chat messages, with `&` colour codes. |

`ui.title` is present in the default config but is not currently read; the
station title is always "Cooking Station".

`recipes.yml` holds one section per recipe:

```yaml
steak:
  display-name: "Steak"
  ingredients:
    - BEEF:1                 # or nexo:<item_id>:<amount>
  results:
    perfect: "COOKED_BEEF:1:&6&lHeavenly Steak"
    good: "COOKED_BEEF:1:&eSteak"
    failed: "COOKED_BEEF:1:&8Burnt Steak"
  needle-speed: 3            # ticks between needle steps
  good-zone: 2               # slots either side of centre that count as good
```

Results can also use a structured form with `item`, `name`, `lore` and `effect`
(`type`, `amplifier`, `duration` in ticks). Recipes saved by the editor use this
form. The comments at the top of the bundled `recipes.yml` describe both formats.

## Building

The project uses Maven (no wrapper is included):

```sh
mvn package
```

The plugin jar is written to `target/BetterCooking-<version>.jar`. Copy it to the
server's `plugins/` folder.

## License

Apache License 2.0. See `LICENSE`.
