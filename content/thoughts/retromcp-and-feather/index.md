---
title: RetroMCP & Feather
date: 2026-12-18
---

I've been playing a lot of Beta Minecraft lately (an instinctive fear response to final exams) and I got the idea to explore its modding scene (to convince my brain I'm not completely slacking). Perhaps thanks to the recent trend of "Golden Age Minecraft", the tools for modding ancient versions of the game are still actively used and developed.

Most notably, the [Ornithe][ornithe] and [Babric][babric] projects port the [Fabric][fabric] mod loader to old minecraft versions, up to 1.14.4 and just Beta 1.7.3, respectively. However, many old-school Minecraft modders opt to decompile the Minecraft jar and modify the source directly. The recompiled class files can be distributed to be patched into the game. [RetroMCP][rmcp], a modern rewrite of the original MCP, automates the process of developing mods in this way.

Regardless of the tool, the source code for all but the very earliest versions of the game is completely obfuscated. The community has created various sets of mappings between the obfuscated names and human-readable versions that allow the source to be properly understood. In the MCP method especially, mappings are everything. All development is done on the source code directly, the quality of which depends on the mappings, and your code needs to map back when all is done.

Although a Fabric-based setup is the standard, modern choice, I was interested in RetroMCP primarily. A mod loader and API would make things easier, but it might also take away some of the fun of tweaking the source code. Another benefit of the modern toolchain is compatibility with other mods. Frankly, I don't care. I'll make my own junk. In reality, I am ignorant of the greater context of Minecraft modding. I have never used a mod loader or modding API, nor do I understand the inner workings of the mapping and decompilation process. I have not explored a fraction of the existing options, but I'm just messing around for my own experiments.

{{< break >}}

After a bit of setup, I had a RetroMCP project ready for Beta 1.7.3, one of the most-played versions of old Minecraft. To my great surprise, trying to read a fifteen-year-old decompiled codebase was a nightmare. The obfuscation and compilation of the original code removes a significant amount of information, including comments, generics, class, method, and variable names, annotations, imports, formatting, and exceptions.

As mentioned before, a good set of mappings can smooth some of this out, especially the obfuscated names. Unfortunately, while the automation RetroMCP provides is excellent, the mappings they use leave a lot to be desired. A noticable amount of methods and fields are left unmapped, some of the mappings make no sense, and, worst of all, there is absolutely no package structure. Have fun navigating six hundred unfamiliar Java files in a single directory.

Against all odds, I was able to figure out a little bit of the biome system and implement a tall forest biome, essentially a clone of the vanilla forest with some numbers tweaked. It was actually quite a lot of fun to work through a method and slowly rename all of `var1`, `var2`, ... , `varX`, but that's where my compliments end.

![Tall forest biome](tall-forest.jpg)

Not ready to give up the jar-modding dream, the [Authentic Adventure][authadv] mod for 1.2.5 gave me the idea to try swapping in different mappings to RetroMCP. Though the mod is not for the version I'm interested in, I assumed the idea would transfer. The mappings in question are [Feather][feather], a part of the Ornithe project. Since Ornithe covers a large range of versions, Feather includes a set for Beta 1.7.3.

RetroMCP can understand mappings in Fabric's [Tiny v2][tiny] format. I found exactly the mappings I wanted, in that format, at the [Ornithe Maven][feather-dl]. We need the merged mappings since RetroMCP does not use an intermediary layer like Fabric. It took some minor modifications before the mappings worked, but RetroMCP was eventually able to decompile with Feather.

Unfortunately, it took a bit more to get it to recompile. A few patches to the decompiled source need to be added first, and then you need to fix the exceptions. Somewhere in the compilation and obfuscation steps, we must lose the exception annotations, because they need to be added back before the source is valid. This can be done manually and added to the patch, or you can specify a list of exceptions that will be added automatically. Forty exceptions and thirty minutes into the second method, I copied the list from Authentic Adventure, and it seemed to work.

Though it took me a day to get working, the new source code is miles better. We even get folders to organize all the classes! Working with the Feather mappings is a significant usability improvement. If you want to see for yourself, I've put together all the necessary files and instructions [here][esm]. I also ported the tall forest biome to the new setup as a test. It's included in the repository for your testing.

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

I'm also glad to be able to use Feather in case I ever want to try modding with Ornithe. I'm pretty sure MCP mappings are obsolete. As a final point, I'll note that RetroMCP v1.2 does not map parameter names, even if they are present in the mappings (Feather has them). You can get an even better copy of the source code directly from [Feather][feather] to use as a reference.

[esm]: https://github.com/ericsmoore/retromcp-feather-b1.7.3
[authadv]: https://github.com/BlueStaggo/AuthenticAdventure/tree/main
[feather]: https://github.com/ornithemc/feather
[feather-dl]: https://maven.ornithemc.net/#/releases/net/ornithemc/feather-gen2/b1.7.3+build.2
[ornithe]: https://ornithemc.net
[babric]: https://babric.github.io
[rmcp]: https://github.com/MCPHackers/RetroMCP-Java
[fabric]: https://fabricmc.net
[tiny]: https://wiki.fabricmc.net/documentation:tiny2
