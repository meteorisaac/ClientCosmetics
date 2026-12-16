# Self Cosmetics (Fabric 1.21.11, client-side)

Cosmetic armour trims that are drawn only on *your* player model. Nothing is sent
to the server, no inventory data is modified, and other players see your armour
exactly as it really is.

## Loadout applied

| Armour | Trim pattern | Material |
|---|---|---|
| Diamond helmet | Shaper | Lapis |
| Diamond chestplate | Rib | Emerald |
| Diamond leggings | Rib | Emerald |
| Diamond boots | Rib | Lapis |
| Netherite helmet | Flow | Emerald |
| Netherite chestplate | Dune | Emerald |
| Netherite leggings | Tide | Emerald |
| Netherite boots | Flow | Emerald |

Edit `SelfCosmeticsClient.getCustomTrimFor` to change the combinations.

## Build

1. Install JDK 21.
2. Open the folder in IntelliJ IDEA (or run the Gradle wrapper task once: `gradle wrapper`).
3. `./gradlew build`
4. Drop `build/libs/selfcosmetics-1.0.0.jar` into `.minecraft/mods`.

Requires Fabric Loader 0.16+ and Fabric API is **not** needed - the mod has no
Fabric API calls.

## How it works

`ArmorFeatureRendererMixin` records which entity the armour renderer is currently
drawing, then intercepts `renderTrim`. If that entity is the local player and the
stack matches a loadout entry, it cancels the vanilla trim pass and redraws with
the cosmetic one. Because the override lives entirely in the renderer, removing
the mod leaves your items untouched.
