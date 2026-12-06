# The Hollow Woman  -  Minecraft Forge 1.20.1 horror mod

A 5-block-tall flayed thing wearing a mannequin mask and a wig.

## BUILD THE JAR (about 5 minutes)

1. Install **JDK 17** (https://adoptium.net  ->  Temurin 17).
2. Open a terminal in this folder and run:

       Windows:   gradlew.bat build
       Mac/Linux: ./gradlew build

   The first run downloads Forge + Minecraft files (a few hundred MB). Be patient.
3. Your jar is **build/libs/hollowwoman-1.0.0.jar**
4. Put it in `.minecraft/mods` with **Forge 1.20.1 (47.2.0 or newer)** installed.

To test in a dev client instead: `gradlew runClient`

## HOW SHE BEHAVES

Aggression grows with in-game days (edit `STAGE_DAYS` in HollowWomanEntity.java):

| Stage | Day | Behaviour |
|-------|-----|-----------|
| 0 shy        | 0+  | Only PEEKS around corners. If you stare at her ~1.5 s she is simply gone. |
| 1 curious    | 3+  | Peeks + STALKS you (walks only while you are not looking, freezes when you look) + MIMICS. Fights back if hit. |
| 2 hunting    | 6+  | Once she is noticed she CHASES you. Heartbeat + scream. |
| 3 aggressive | 10+ | Chases, faster, hits harder. |
| 4 relentless | 15+ | Fastest, hardest hitting. |

**1. Peeking** - she appears out of sight behind a wall / tree / hill 12-32 blocks away, stares, tilts her
head, and slides out until her head shows around the corner.

**2. Chase + mimic** - she chases you at stage 2+. At stage 1+ she mimics, at random:
animal sounds (cow, pig, sheep, chicken, wolf, cat, horse, fox, villager, donkey - pitched wrong),
footsteps walking up behind you (matching the block you stand on), your own hurt sound, a door opening,
and she types your LAST CHAT MESSAGE back to you as if you said it.

**3.** *(placeholder - `tickFeatureThree()` in HollowWomanEntity.java is ready for it.)*

## TEST COMMANDS (need op / cheats)

    /hollowwoman peek        spawn her peeking somewhere near you (use survival mode)
    /hollowwoman stage 0-4   force an aggression stage
    /hollowwoman stage -1    back to normal (follows the world day count)

She is also in the creative menu (Spawn Eggs tab).

## NOTES

* She is 0.9 wide x 5 tall: she can NOT path into a 2-high tunnel or tight 1x2 hole. That is your panic room.
* Spawn rate and "sometimes" timing: `ForgeEvents.onPlayerTick` (chance) and `tickMimic` (cooldown).
* Model: `HollowWomanModel.java` (built in code, no extra libraries).
  Texture: `src/main/resources/assets/hollowwoman/textures/entity/hollow_woman.png` (128x128, paint over it freely).
* Uses only vanilla sounds, so no sound files are needed.
