![Gun Fu](images/gun-fu.jpg)

# Gun Fu

Close-quarters gun takedowns for GTA VI. Walk up to somebody with a pistol, press one key, and pull the trigger yourself.

**[Download the latest version](../../releases/latest)**

## What it does

- **Five executions.** The move waits for you: every shot is your own click, from your own gun and your own ammo.
- **Throw and hold.** Throw somebody over your back and keep hold of their arm. Your gun stays free, so you can aim and shoot anybody else.
- **Made for screenshots.** Pause in the middle of a move and open the photo studio. The pose stays frozen until you're back.
- **Keyboard, Xbox and PlayStation controllers.** You can change the keys and buttons in the menu.

## Which file do I need?

| You use | Download |
|---|---|
| The Kerosene menu (0.10.0 or newer) | `GunFu-1.0.4-Kerosene.zip` |
| No menu at all | `GunFu-1.0.4-Standalone.zip`, with its own menu on F7 |

Both need ViceHook 0.3.4 or newer and the Xbox Series game build 1.0.2.1. Never install both.

## Install

1. Close the game.
2. Drag the `mods` folder from the zip into your game folder, the one with `vodka.exe` in it.
3. Start the game.
   - **Kerosene:** F4 > Addons > Gun Fu
   - **Standalone:** F7, or LB + View (L1 + Create) on a controller

## Controls

| | Keyboard and mouse | Xbox | PlayStation |
|---|---|---|---|
| Execution | G | LB + R3 | L1 + R3 |
| Throw and hold | T | LB + L3 | L1 + L3 |
| Shoot | Left click | RT | R2 |
| Finish the one you hold | G | A | Cross |
| Go down on the ground with them | T | D-pad down | D-pad down |
| Let them go | Space | B | Circle |
| Pause, photo studio | Esc | Menu | Options |

PlayStation controllers (DualSense, DualSense Edge, DualShock 4) need Gun Fu 1.0.4 or newer.

An execution lets go by itself if you don't shoot for about 8 seconds.

## The standalone menu

![The standalone menu](images/menu.png)

## Something doesn't work?

- **Nothing happens on G:** you need a pistol in your hand and somebody right in front of you, on even ground. It doesn't work in a car or on story characters.
- **The Status line says "Off":** there's no switch for it, the text after "Off" is the reason:
  - "needs game build 1.0.2.1" or "the game's skeleton routines aren't where 1.0.2.1 has them": update to Gun Fu 1.0.2 or newer.
  - "wrong game version": your game is another version. Only the Xbox Series build 1.0.2.1 works.
  - "game code was changed": another mod or your launcher did that. Try it with only the mods Gun Fu needs, and send the log.
  - "after a fault: restart": restart the game.
- **"Gun Fu is in the mods folder twice":** keep only one `GunFu.asi`.
- **Still stuck?** Open an [issue](../../issues) with your `mods\ViceHook.log` and the name of your launcher. The log can hold folder names of your PC, so take your Windows user name out first.

## Uninstall

Close the game and delete `GunFu.asi` from the `mods` folder. The standalone version also leaves a `GunFu.ini` there.

---

A mod by Continental Mods. Licences of the code libraries it uses: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

An unofficial fan mod for single player. Not affiliated with or endorsed by Rockstar Games or Take-Two Interactive. It contains no game files.
