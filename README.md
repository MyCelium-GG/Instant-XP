![InstantXP](docs/img/page/title.png)

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/instant-xp-pickup"><img src="https://img.shields.io/curseforge/dt/1726939?style=flat-square&logo=curseforge&logoColor=white&label=downloads&color=F16436" alt="CurseForge downloads"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/instant-xp-pickup/files"><img src="https://img.shields.io/badge/Minecraft-26.1%20--%2026.4-62B47A?style=flat-square" alt="Minecraft 26.1 to 26.4"></a>
  <img src="https://img.shields.io/badge/loaders-Fabric%2C%20Forge%2C%20NeoForge-1E88E5?style=flat-square" alt="Fabric, Forge, NeoForge">
  <img src="https://img.shields.io/badge/side-server%20only-8E44AD?style=flat-square" alt="Server only">
  <img src="https://img.shields.io/badge/Java-25-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25">
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="https://img.shields.io/badge/requires-Mycel-F16436?style=flat-square&logo=curseforge&logoColor=white" alt="Requires Mycel"></a>
  <a href="https://wiki.mycelium-gg.org/instantxp/"><img src="https://img.shields.io/badge/docs-wiki-0A7BBB?style=flat-square" alt="Docs on the wiki"></a>
  <a href="https://github.com/MyCelium-GG/Instant-XP/blob/main/LICENSE"><img src="https://img.shields.io/github/license/MyCelium-GG/Instant-XP?style=flat-square&color=F2C14E" alt="License"></a>
</p>

<p align="center">
  <a href="https://wiki.mycelium-gg.org/instantxp/"><img src="docs/img/page/b-wiki.png" alt="Wiki" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="docs/img/page/b-mycel.png" alt="Get Mycel" height="45"></a>
</p>

![Before: a field full of XP orbs. After: the same field, empty](docs/img/page/before-after.png)

![What it does](docs/img/page/h-what-it-does.png)

After a big fight or at a mob farm, XP orbs lie everywhere and slowly float after you. With InstantXP you get them right away. Every orb within 8 blocks is picked up as if you had walked over it.

Mending still repairs your gear, and the sounds and statistics work as usual. A small **+XP** above your hotbar shows how much you just got.

![+75 XP shown above the hotbar](docs/img/page/xp-counter.png)

![Put your XP in a bottle](docs/img/page/h-put-your-xp-in-a-bottle.png)

Sneak and use an empty glass bottle to store 50 XP in a Bottle o' Enchanting. Throw it later and you get exactly that much back. Save your levels before a dangerous trip, or give some to a friend.

![The hotbar with three Bottles o' Enchanting that hold 50 XP each](docs/img/page/xp-bottles.png)

![Dying hurts less](docs/img/page/h-dying-hurts-less.png)

When you die in vanilla, most of your XP is gone. Here, half of it waits in a bottle where you died. Pick it up and throw it to get it back.

![Change how it works](docs/img/page/h-change-how-it-works.png)

The pickup distance goes from 1 to 64 blocks. How much fits in a bottle and how much you keep when you die are settings too.

![How to install](docs/img/page/h-how-to-install.png)

Put InstantXP and Mycel, the small library all our mods use, into your mods folder. On Fabric you also need Fabric API. On a server, only the server needs it. In singleplayer, put it into your own game.

- **Minecraft**: 26.1 to 26.4
- **Loaders**: Fabric, Forge and NeoForge
- **Java**: 25
- **Languages**: English, German, Spanish, French, Dutch, Brazilian Portuguese, Russian, Polish, Italian, Japanese, Simplified Chinese

![Settings](docs/img/page/h-settings.png)

The settings are in `config/instantxp.json`. You can also change them in game: from the mod list, on Fabric with Mod Menu, or with `/mycel set instantxp`.

| Key | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Master switch. Set it to `false` and the mod does nothing at all until you flip it back. |
| `radius` | `8` | Collection radius in blocks around each player. Anything from 1 to 64. Smaller feels closer to vanilla, larger turns you into a walking XP vacuum. |
| `xpBottles` | `true` | Sneak and use an empty glass bottle to bottle your XP. |
| `bottleXp` | `50` | XP points that go into one bottle, from 1 to 1000. Players with less XP fill a bottle with what they have. |
| `xpCounter` | `true` | Show the XP you just picked up above the hotbar. |
| `deathBottle` | `true` | When you die, part of your XP is left in a Bottle o' Enchanting instead of a few orbs. |
| `deathBottlePercent` | `50` | How much of your XP goes into the death bottle, from 1 to 100 percent. |

![Anonymous stats](docs/img/page/h-anonymous-stats.png)

InstantXP can send anonymous stats and errors in its own code. In your own game a screen asks you first, and nothing is sent before you agree. On servers it is on unless the owner sets `shareStats` and `shareErrors` to `false` in `config/mycel.json`. Nothing is sent on the very first start. [What is sent](https://wiki.mycelium-gg.org/privacy#stats-instantxp)

Every detail is on the wiki.

<p align="center">
  <a href="https://wiki.mycelium-gg.org/instantxp/"><img src="docs/img/page/b-wiki.png" alt="Wiki" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="docs/img/page/b-mycel.png" alt="Get Mycel" height="45"></a>
</p>

![More from MyCelium](docs/img/page/h-more-from-mycelium.png)

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/anvil-cost-calculator"><img src="docs/img/page/b-anvil-cost-calculator.png" alt="Anvil Cost Calculator" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/auto-block-refiller"><img src="docs/img/page/b-autoblockrefiller.png" alt="AutoBlockRefiller" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/better-librarians"><img src="docs/img/page/b-better-librarians.png" alt="Better Librarians" height="45"></a>
</p>
