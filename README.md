# MonkeyShoot

A free one-on-one shooter for Windows. Two monkeys, the same gun for both, and new rules every round.

**[Page and download](https://dmitrijnovoslavskij.github.io/monkeyshoot/)**, or take `MonkeyShoot.exe` from this repository. One file, nothing to install. Windows 10 or 11, 64-bit.

## Start

1. Run `MonkeyShoot.exe`. It is not signed, so Windows shows a blue window the first time: **More info**, then **Run anyway**.
2. Alone: choose a bot and start.
3. With a friend: you both need the same version. The lobby shows a code of six characters, he types it in under **Join**.

If Windows asks about the network, allow it. The two computers talk directly, without a game server. To find each other they use public MQTT brokers and STUN servers, so your IP address is visible to your opponent. Some mobile and office networks do not let two computers connect like that.

## Modes

Normal, Jetpack, Haste, FPV drone, Ricochet, Hot potato, Drunk and Recoil jump. The host chooses which may come up, and can mix two at once.

## Worth knowing

- Bullets go to the middle of the screen: no spray pattern, no penalty for running. Only shotguns scatter.
- The hitbox is the drawn body, in every movement.
- Somersault: jump forward looking down, back looking up, or sideways looking far up or down.
- The delay is evened out for both players. Slow connections are refused.
- There is no protection against cheating. Play with people you know.
- All keys, the sound and the picture quality are in the settings, which are kept in a `.cfg` file next to the program.

## Build

`MonkeyShoot-src.zip` holds everything: C++17, Win32 and OpenGL 2.1, no engine. `build.sh` builds it with MinGW-w64. `test.cpp` checks the rules without a window: `g++ -O2 -std=c++17 -include memory test.cpp -o test -lpthread && ./test`.

## Licence

Code: GNU GPL v3, see `LICENSE`. Surfaces, skies and sounds: CC0. `stb_image.h`: public domain. Lettering on the page: Bowlby One and Sofia Sans, SIL Open Font License. Names of guns belong to their makers, who have nothing to do with this game.
