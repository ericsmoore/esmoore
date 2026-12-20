---
title: RetroMCP & Feather
subtitle: for Beta 1.7.3 Modding
date: 2026-12-19
draft: true
---

I've been playing a lot of Beta Minecraft lately (an instinctive fear response to final exams), and I got the idea to explore its modding scene (to convince my brain I'm not completely slacking). Surprisingly, I found that the tools for modding ancient versions of the game are still actively used and developed, albeit a little janky. This is an account of my experiment to get things working just the way I wanted.

A common recommendation is to use [Ornithe][ornithe] or [Babric][babric], both of which port the modern [Fabric][fabric] mod loader to old Minecraft versions. However, many old-school modders instead decompile the Minecraft jar and modify the source directly, a method called jar-modding. The recompiled class files are distributed and patched into the game. [RetroMCP][rmcp], a modern rewrite of the original MCP, automates the process of developing mods in this way.

Although Fabric is the modern standard, I'm interested in RetroMCP for the freedom and simplicity it allows. A mod loader and API would make things easier, but it might also take away some of the fun of tweaking the source code. Another benefit of the modern toolchain is compatibility with other mods, but frankly, I don't care.

Regardless of the tool, the classes in all but the very earliest versions of the game are completely obfuscated. The community has created various sets of mappings between the obfuscated names and human-readable versions, allowing the source to be properly understood. For the MCP method in particular, mappings are everything. All development is done on the decompiled source code directly, and the quality depends on the mappings.

{{< break >}}

After a bit of setup, I had a RetroMCP project ready for Beta 1.7.3, one of the most-played versions of old Minecraft. To my great surprise, trying to read a fifteen-year-old decompiled codebase was a nightmare. The obfuscation and compilation of the original code leave a significant amount of information missing, including comments, generics, annotations, imports, formatting, and class, method, and variable names.

As I mentioned before, a good set of mappings can smooth out some of this, especially the obfuscated names. Unfortunately, while the automation RetroMCP provides is excellent, the MCP-based mappings it uses leave a lot to be desired. A noticeable number of methods and fields are left unmapped, some of the names make no sense, and, worst of all, there is absolutely no package structure. Have fun navigating six hundred unfamiliar Java files in a single directory.

I was miraculously able to figure out a little bit of the biome system and implement a tall forest biome, essentially a clone of the vanilla forest with some numbers tweaked. It was actually quite a lot of fun to work through a method and slowly rename all of `var1`, `var2`, ... , `varX`, but the experience was rough overall.

![Tall forest biome](tall-forest.jpg)

Not ready to give up the jar-modding dream, the [Authentic Adventure][authadv] mod for 1.2.5 gave me the idea to try swapping in different mappings to RetroMCP. Authentic Adventure uses [Feather][feather], the mappings of the Ornithe project. Though the mod is not for the version I'm interested in, I assumed the idea would transfer. Since Ornithe covers a large range of versions, I knew there was hope.

RetroMCP can read mappings in Fabric's [Tiny v2][tiny] format. I found exactly the ones I needed, in that format, at the [Ornithe Maven][feather-dl]. It is important to use the merged mappings, since RetroMCP does not use an intermediary layer like Fabric. It took some minor modifications before the mappings worked, particularly with the inner classes, but RetroMCP was eventually able to decompile with Feather.

Unfortunately, it took even more to get it recompiling. A few patches to the decompiled source need to be added first, mostly access errors and decompilation artifacts. Secondly, somewhere in the compilation and obfuscation steps, all the method exception declarations are lost. Until you add them back, the code won't compile. This can be done manually and added to the patch, or you can specify a list of exceptions to be added automatically at decompilation.

Forty exceptions and thirty minutes into making my exception list, I decided to copy the list from Authentic Adventure. It seemed to work. I suppose the Feather mappings are stable and the versions are close enough. As far as I can tell, extra exceptions don't do anything but clutter the file, and I'm lazy, so I left it.

At this point, RetroMCP is able to decompile and recompile without errors thanks to the patch and exceptions. It took me a few hours to get everything working, but the new source code is much more thoroughly mapped. Working with the Feather mappings is a significant usability improvement. Best of all, you get all the classes in labeled directories!

```
minecraft (MCP)                  minecraft (Feather)
|-- client/                      |-- block/
|   |-- Minecraft.java           |-- client/
|   `-- MinecraftApplet.java     |-- crafting/
|-- isom/                        |-- entity/
|   `-- IsomPreviewApplet.java   |-- inventory/
`-- src/                         |-- isom/
    |-- Achievement.java         |-- item/
    |-- AchievementList.java     |-- locale/
    |-- AchievementMap.java      |-- nbt/
    |-- AxisAlignedBB.java       |-- network/
    |-- BiomeGenBase.java        |-- stat/
    |-- BiomeGenDesert.java      |-- util/
    `... (600+ classes)          `-- world/
```

If you want to try RetroMCP with Feather yourself, I've put together all the necessary files and instructions in this [repository][esm]. The experience is a lot better with decent mappings, so I'll be using them for my experiments henceforth. As a first, I ported my tall forest and included it for testing---check it out.

Now it's Yourcraft!

[esm]: https://github.com/ericsmoore/retromcp-feather-b1.7.3
[authadv]: https://github.com/BlueStaggo/AuthenticAdventure/tree/main
[feather]: https://github.com/ornithemc/feather
[feather-dl]: https://maven.ornithemc.net/#/releases/net/ornithemc/feather-gen2/b1.7.3+build.2
[ornithe]: https://ornithemc.net
[babric]: https://babric.github.io
[rmcp]: https://github.com/MCPHackers/RetroMCP-Java
[fabric]: https://fabricmc.net
[tiny]: https://wiki.fabricmc.net/documentation:tiny2
