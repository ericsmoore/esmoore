---
title: RetroMCP & Feather
date: 2026-12-17
---

I've been playing a lot of Beta Minecraft lately (an instinctive fear response to final exams) and I got the idea to explore its modding scene (to convince my brain I'm not slacking completely). Perhaps thanks to the recent trend of "Golden Age Minecraft", the tools for modding ancient versions of the game are still actively used and developed.

Most notably, the [Ornithe][ornithe] and [Babric][babric] projects port the Fabric mod loader to old minecraft versions, up to 1.14.4 and just Beta 1.7.3, respectively. Various APIs can be used to further simplify the development process. However, many old-school Minecraft modders opt to decompile the Minecraft jar and modify the source directly. The recompiled class files can be distributed and patched into the game. [RetroMCP][rmcp], a modern rewrite of the original MCP, automates the process of developing these kinds of mods.

[ornithe]: https://ornithemc.net
[babric]:  https://babric.github.io
[rmcp]:    https://github.com/MCPHackers/RetroMCP-Java

Regardless of the tool, the source code for all but the very earliest versions is completely obfuscated. The community has created various sets of mappings between the obfuscated names and human-readable versions that allow the source to be properly understood. In the MCP method especially, mappings are everything, since the development is done on the decompiled and deobfuscated source code directly, and your modified source needs to map back so it works with the base game.

Although a Fabric-based setup is the standard, modern choice, I was interested in RetroMCP primarily. An API would make things easier, but it might also take away some of the fun of tweaking source code. Another benefit of the modern toolchain is compatibility with other mods. Frankly, I don't care. I'll make my own junk. In reality, I am ignorant of the greater context of Minecraft modding. I have never used a mod loader or modding API, nor do I understand the inner workings of the mapping and decompilation process. I have not explored a fraction of the existing options, but I'm just messing around for my own experiments.

{{< break >}}

After a bit of setup, I had a RetroMCP project ready for Beta 1.7.3, one of the most-played versions. To my great surprise, trying to read a fifteen-year-old decompiled codebase was a nightmare. The obfuscation and compilation of the original code removes a significant amount of information, including comments, generics, class, method, and variable names, annotations, imports, formatting, and exceptions.

As mentioned before, a good set of mappings can smooth some of this out, especially the obfuscated names. Unfortunately, while the automation RetroMCP provides is excellent, their mappings leave a lot to be desired. A noticable amount of methods and fields are left unmapped, some of the mappings make no sense, and, worst of all, there is absolutely no package structure. Have fun navigating six hundred unfamiliar Java files in a single directory. 

Against all odds, I was able to figure out a little bit of the biome system and implement a tall forest biome, essentially a clone of the vanilla forest with some numbers tweaked. It was actually quite a lot of fun to work through a method and slowly rename all of `var1`, `var2`, ... , `varX`, but as for the rest of the experience, I have no compliments to give.

![Tall forest biome](tall-forest.jpg)

Not ready to give up the jar-modding dream, the [Authentic Adventure][authadv] mod for 1.2.5 gave me the idea to try swapping in different mappings for RetroMCP. Though the mod doesn't match the version I'm interested in, I assumed it would be close enough. The mappings in question are [Feather][feather], a part of the Ornithe project. Since Ornithe covers a large range of versions, Feather includes a set for Beta 1.7.3.

[authadv]: https://github.com/BlueStaggo/AuthenticAdventure/tree/main 
[feather]: https://github.com/ornithemc/feather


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
    |-- BiomeGenForest.java      `-- world/
    `... (600+ classes)
```




[esm]: https://github.com/ericsmoore/retromcp-feather-b1.7.3
