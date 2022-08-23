# pm2hw

A flasher for all Pokemon mini Flash Cards (that I can actually test).

pm2hw aims to be a tool to interface with all hardware related to the [Pokémon mini](https://www.pokemon-mini.net/).

It provides both a [GUI](gui) and a [CLI](reference) in addition to acting as a Python library for interacting with PM ROMs and flash cards.

If you are completely new to ROMs or flash carts, check out the [Overview](Overview) section next. Otherwise jump to whichever topic you want help with from the [Index](#Index).

## Support summary

Currently it supports flashing/dumping the DITTO mini and the PokeCard512 rev 2.1.

Unsupported linkers/cards/systems (roughly in priority order):

* The new DITTO mini linker, whenever it's released
* [PokeCard512 rev 1](https://github.com/logicplace/pm2hw/issues/15) all versions (how many?)
* [PokeCard512 rev 2](https://github.com/logicplace/pm2hw/issues/14) versions 1 and 2
* [PokeCard512s via DITTO mini Flasher](https://github.com/logicplace/pm2hw/issues/22)
* [Pokémon Channel](https://github.com/logicplace/pm2hw/issues/19)
* [JustBurn's flash card](https://github.com/logicplace/pm2hw/issues/23)
* DarkFader's flash card (were these even sold?)

## Index

* [Overview](Overview)
  * [Graphical interface overview](Graphical_interface_overview)
    * [Linker view](Linker_view)
    * [Game view](Game_view)
  * [Flashing ROMs to your card](Flashing_ROMs_to_your_card)
  * [Dumping ROMs from your card](Dumping_ROMs_from_your_card)
  * [Command line reference](Command_line_reference)