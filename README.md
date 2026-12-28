# Reload CMD

**Change the server while people play.** Items, monsters, drops, shops, quests: read again in a moment, without a restart. A mistake in a file never closes the server.

**Shinsoo Lab** release for **Metin2 Marty 5.9**

![The category Reload of the GM wiki](images/gm-wiki-reload.jpg)

| Kinds of data | Spoiled files tried | Times the server closed | Stop of the game for 11156 items |
|:---:|:---:|:---:|:---:|
| **16** | **400+** | **0** | **0.1 s** |

## A mistake? Nothing changes

Every line is checked **before** anything is touched. With one mistake the server goes on with the data it had, and tells you the file, the line and the reason.

![A mistake in a file](images/gm-wiki-reload-error.jpg)

## What it reads again

| | |
|---|---|
| **Items and monsters** | with shops, refining, bonuses, skills and banned words |
| **Drops** | common, of each monster, of the chests |
| **The world** | groups, monsters and NPCs of the map |
| **Quests** | the conversations are closed first, the timers keep going |
| **Crafting** | cube, fishing, dews, dragon stones, strength of the skills |
| **The server** | texts, levels of the commands, game masters, limits of the channels, OX questions |
| **Our systems** | settings of pets, mounts, belts, missions, explorations and admin panel |

## Why it is different

- **All or nothing.** The old data step aside and come back whole if a file cannot be read.
- **Nobody is left behind.** Living monsters use the new values at once. Items in the bags, open shops, cubes and conversations are moved to the new data, or closed first.
- **Check before.** Read the files and see the mistakes, without changing anything.
- **Undo.** One command returns to the data of before.
- **All the channels.** One command, and each core answers.
- **In the chat or with the mouse**, in a category of its own in our SL Admin Panel.
- **It tells how long it took**, in milliseconds.

Small corrections can be done with people in the game. Big updates, and everything that needs a new client, belong in a maintenance.

## Status

Played on Windows, one channel. Not tested yet: more channels, many players online, FreeBSD and Linux.

> This page is a preview: it shows the system, it does not contain it.

## Credits

Made by **Shinsoo Lab** for Marty 5.9. The idea of reloading more files comes from the topic "Expanded reload commands" of metin2.dev: everything here was written again.

Metin2, its models, icons and sounds belong to their respective owners. The pictures were taken in Marty 5.9.
