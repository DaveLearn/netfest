# Netfest

A launcher for LAN party games that run in a browser tab.

**Play:** <https://davelearn.github.io/netfest/>

This repo is only the launcher page. Each game port lives in its own repo and
publishes its own site, so they can be updated independently:

| Repo | Games |
|---|---|
| [qz-web](https://github.com/DaveLearn/qz-web) | Freedoom, Quake Champions: Doom Edition, WhoDunIt |
| [armagetron-web](https://github.com/DaveLearn/armagetron-web) | Armagetron Advanced |
| [notblood-web](https://github.com/DaveLearn/notblood-web) | NotBlood |
| [openra-web](https://github.com/DaveLearn/openra-web) | OpenRA: Red Alert, Tiberian Dawn, Dune 2000 |
| [srb2kart-web](https://github.com/DaveLearn/srb2kart-web) | SRB2Kart |
| [mrboom-web](https://github.com/DaveLearn/mrboom-web) | Mr.Boom |

## Being investigated

Games we're looking into porting next. Nothing is promised yet:

- [Hedgewars](https://github.com/hedgewars/hw): turn-based artillery battles between hedgehogs

## Adding a game

Publish the port to GitHub Pages from its own repo, then add an entry to
`games.json`:

| Field | Meaning |
|---|---|
| `name`, `blurb` | Title and a one-line description |
| `files` | What the player needs, such as "Ready to play" |
| `url` | Where it runs, relative to this page (`../<repo>/`) |
| `image` | A 4:3 cover in `art/`; only use art you're allowed to publish |
| `pixelated` | `true` to keep low-resolution art sharp |
| `wordmark` | Text to show when there's no `image` |

There's no build step. GitHub Pages serves the `main` branch as it is.

The cover art comes from the [Freedoom project](https://freedoom.github.io/) and
[Armagetron Advanced](https://www.armagetronad.org/); their licences are in `licenses/`.
The QC:DE logo is from Quake Champions: Doom Edition, and the NotBlood logo is
from [NotBlood](https://github.com/clipmove/NotBlood). The WhoDunIt cover is
the mod's own art, by its authors. The Red Alert, Tiberian
Dawn and Dune 2000 covers use logos from [OpenRA](https://www.openra.net) (GPL-3.0).
The SRB2Kart cover is the game's title screen, by [Kart Krew](https://github.com/STJr/Kart-Public),
and so is the Mr.Boom cover, by [Remdy Software](https://github.com/Javanaise/mrboom-libretro) (MIT).
