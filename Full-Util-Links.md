# Mirror for [the303.org](https://the303.org/tutorials/index.html).


# HL1/Goldsrc Scripting util Links:

- [Alliedmodders forums](https://forums.alliedmods.net/index.php)  
- [TWHL (The Whole Half-Life)](http://twhl.info/)
- [Sourcemodding.com GoldSrc section](http://www.sourcemodding.com/tutorials/goldsrc/)
- [Wavelength.net Articles](http://articles.thewavelength.net/category/2/)
- [RunThinkShootLive](http://www.runthinkshootlive.com/)
- [Sven Manor (Mapping For Sven Co-op)](https://sites.google.com/site/svenmanor/) (if the [entityguide is unavailable use this link](https://sites.google.com/site/svenmanor/entityguide).)
- [fnky's Sven Co-op mapping repository](https://github.com/fnky/svencoop-mapping)
- [The SnarkPit](http://www.snarkpit.net/)
- [LiveWires List Of Mapping Resources](https://steamcommunity.com/sharedfiles/filedetails/?id=630932023)
- [ValveDeveloperUnion Archive](https://valvedev.info/)


# Tools & Plugins:

- [Hl-Texture tools - Wad & Sprite Creation Utility](https://github.com/yuraj11/HL-Texture-Tools)
- [Wadmaker & Spritemaker by captiain P](https://github.com/pwitvoet/wadmaker#readme)
- [GoldSrc multi-tool extractor](https://www.moddb.com/games/half-life/downloads/gssmt-v004)
- [Half-Life SDK (can also be downloaded through steam)](http://www.moddb.com/games/half-life/downloads/half-life-sdk-23)
- [BSPGUY by w00tguy - A BSP editing/ripping, viewing BSP multi-tool](https://github.com/wootguy/bspguy)
- [Nem's Crafty BSP Viewer Tool](http://nemesis.thewavelength.net/index.php?p=45)
- [ModDb's Half-Life Section](http://www.moddb.com/games/half-life/downloads)
- [GameBanana's GoldSrc General Tools Section](http://gamebanana.com/tools/games/5250)
- [GameBanana's Half-Life Tools Section](http://gamebanana.com/tools/games/34)
- [GameBanana's CS1.6 Tools Section](http://gamebanana.com/tools/games/4254)
- [Sourcemodding.com GoldSrc Tools Archive](http://www.sourcemodding.com/resources/tools/)
- [RIPENT - BSP entity ripper](http://carlfoust.tripod.com/ripent/ripent.html)
- [BSPedit](http://filebase.bots-united.com/index.php?act=view&id=177)
- [Half-Life Zone Editing tools (archive link)](https://web.archive.org/web/20180214151141/http://www.halflifezone.com/downloads/hl-editing-tools)

## Mapping Specific:

- [J.A.C.K Map Editor](http://jack.hlfx.ru/en/)
- **SvenCraft** (obtained via Steam Sven Co-op SDK: `common\Sven Co-op SDK\mapping\hammer`)
- [Sledge Map Editor](http://sledge-editor.com/)
- [Hammer 3.5.3 by Yo-Den](http://gamebanana.com/tools/5538)
- [VHLT - Hammer Compile Tools](https://web.archive.org/web/20191204193024/https://forums.svencoop.com/showthread.php/42174-Vluzacn-s-ZHLT-v34-Update)
- [Unofficial TrenchBroom HalfLife config Patch](https://cdn.discordapp.com/attachments/308480171353309184/563348066682535936/TB2019.4_HL_gameconfig_v20190404-0800.zip) (for TB2019.4RC1 thru to TB2019.5RC4)
- [TrenchBroom site](https://www.kristianduske.com/trenchbroom/)

## Modelling Specific:

- [Current Sven Coop Studiomdl.exe](http://www.the303.org/backups/sven_studiomdl_2019.rar)
- [Crowbar MDL decompiler and GUI compile tool](https://steamcommunity.com/groups/CrowbarTool)
- [Half-Life Asset Manager - GoldSrc MDL viewer/light editor](https://github.com/SamVanheer/HL_Tools/wiki/Half-Life-Asset-Manager)
- [P2MV Model Viewer (Xash only viewer)](http://gamebanana.com/tools/6112)
- [Game Zombie 3DSmax SMD Tools](https://knockout.chat/thread/806/1)
- [WallWorm 3Dsmax Tools & Utilities](http://wallworm.com/)
- [Blender SMD tools](https://steamcommunity.com/groups/BlenderSourceTools#announcements)
- [Wunderboy's Tools and 3DSMax Plugins](https://www.wunderboy.org/valve-hl1goldsrc-sdk-tools/)
- [fragMOTION editor (built-in SMD support)](http://fragmosoft.com/fragMOTION/index.php)
- [kHED lightweight editor (built-in SMD support)](http://khed.glsl.ru/index.php?page=home)

## Mapping:

- [Admers Advanced terrain creation tutorial](https://twhl.info/wiki/page/Tutorial%3A_Advanced_Terrain_Creation)
- [Solidhint tip with VHLT](https://www.msremake.com/threads/vhlts-solidhint.6114/)
- [StarBlarty's func_detail document](https://docs.google.com/document/d/1XYpW70E8bgSi-uSwUqBSH6RQIplrBV_gtkW9TL6Uk9c/edit?usp=sharing)
- [VHLT Map optimization tutorial thread](https://twhl.info/wiki/page/Tutorial%3A_Total_Map_Optimisation_Part_1_%28wpoly%2C_epoly%29)
- [func_vehicle CS1.6 tutorial](https://gamebanana.com/tuts/12469)

If you are coming from a Source Engine background, this quick reference will show common equivalents:

```plaintext
func_brush -> func_wall
func_detail -> func_detail (loaded with zhlt.fgd)
I/O system -> multi-manager (turn off smartedit to add outputs)
prop_static -> env_sprite with model path or cycler_sprite or item_generic (OPfor, CZ & Sven entity)
prop_dynamic -> monster_generic (with scripted_sequence to activate animations)
nodraw, tooltextures, etc. -> zhlt.wad (get Vluzacn's Map Compile Tools). Also Nodraw = "NULL"
```

# Models & Wads downloads:

- [Wally wad editor](https://www.moddb.com/mods/goldsource-data-base/downloads/wally)  
- [17buddies GoldSrc Model Downloads](https://www.17buddies.rocks)  
- [Gamer-Lab GoldSrc Content Downloads Resource](http://gamer-lab.com/eng/goldsrc)  
- [The Half-Life High Definition Pack](http://half-life.wikia.com/wiki/Half-Life_High_Definition_Pack)  

# **Coding:**

- [Solokillers updated HLSDK that is compatible with VS2017](https://github.com/SamVanheer/halflife-updated)  
- [Original HL SDK by Valve (works on Steam, could fail on WON)](https://github.com/ValveSoftware/halflife)  
- [HL SDK 2.3, the one that works best with WON](https://www.moddb.com/games/half-life/downloads/half-life-sdk-23)  
- [Sourcemodding programming tutorial list](https://www.sourcemodding.com/tutorials/goldsrc/programming/)  
- [Engine notes from metamod.org](http://metamod.org/engine_notes.html)  
- [Wavelength coding tutorials](http://articles.thewavelength.net/section/7/)  

Some notes from various people:

- Learn the basics of C/C++; most problems people have are basic C/C++ mistakes and not related to HL1.
- Start small, go bigger. Beginners often want to turn HL1 into Unreal Engine 4 without knowing how to make a simple entity.
- Have patience; you can't program a new weapon in 30 seconds and expect it to work as you'd like.
- Avoid copying/pasting code blindly without understanding it.
- Always make clean and documented code (don't be like Valve).
- Use VCS if you know how to (git, SVN, Perforce...).
- Making a MP mod? Support Linux for more dedicated servers.
- Ideally, use CMake to manage project files; it’s easier for cross-platform work.

# Video Tutorials:

- [RunThinkShootLive's Hammer Beginner stream tutorial](https://www.youtube.com/watch?v=KUfl3ZixfWw)  
- [RunThinkShootLive's Level Design Academy Playlist](https://www.youtube.com/playlist?list=PLqbW6AL5XR4ouIc_g8sk_qMxzVHqVxmKy)  
- [Modelling For GoldSrc In Blender Series](https://www.youtube.com/playlist?list=PL9CPpo_1svGNnZI1iPL2peExsuPk3gYWN)  
- [Animated Helicopter In Blender Tutorial](https://www.youtube.com/watch?v=ZWf1OGSaGXg)  
- [Transparent Textures](https://www.youtube.com/watch?v=f6iuIia2eEA)  
- [Animated Textures](https://www.youtube.com/watch?v=EQKjj4pWBDw)  
- [Creating a Mod playlist & Hammer](https://www.youtube.com/playlist?list=PL58AL7OYUjPHwV_mRqygim3y36vcks4TW)  
- [GoldSrc Programming and other playlists](https://www.youtube.com/user/SourceModding/playlists)  
- [kHED simple prop by the303](https://www.youtube.com/watch?v=-VKgzJygHA4)  

# Communities:

- [The Whole Half-Life](http://twhl.info/) (forums & discord)  
- [GameBanana](http://gamebanana.com)  
- [SourceModding Discord Server](http://www.moddb.com/groups/source-developers/news/the-source-modding-community-discord-server)  
- [Sven Co-Op general discord](https://discordapp.com/invite/svencoop)  
- [Sven Co-Op modding Discord](https://discord.gg/hDSrpCDXhD)  
- [Half-Life Creations Forums](http://www.half-lifecreations.com/forums/) (Down)  
- [Alliedmodders forums](https://forums.alliedmods.net/index.php)  

# Legacy Content:

- [The Valve ERC](https://web.archive.org/web/20080328164055/http://collective.valve-erc.com/index.php?doc=1047496381-02062100)  
- [Slackillers Collection Of Legacy HL Tools](http://www.slackiller.com/hlprograms.htm)  
- [Snarkpit Forums](http://www.snarkpit.net/index.php?s=forums&f=3&no=0)  

Legacy modelling docs:  
- [CS1.6 Playermodel Tutorial](https://web.archive.org/web/20071010070856/http://www.dosfx.com/tutorials/csgirl/default.asp)  
- [HLDM playermodel method](http://articles.thewavelength.net/161/)  
- [PlanetQuake's Half-Life Tutorials](https://web.archive.org/web/20040627030738/http://www.planetquake.com/polycount/resources/halflife/tutorials.shtml)  
- [Legacy 3DSmax Plugins](http://pages.videotron.com/browser/)  
- [PeterTheGoats SMD converter](https://github.com/Petethegoat/smdConverter/releases) (for older versions blender SMD tools)  
- [GS-HL Tools archive](https://sites.google.com/site/gshltools/system/app/pages/sitemap/hierarchy)  

Legacy mapping docs:  
- [Unknownworlds Big Forum Thread on Half-Life Modding](http://forums.unknownworlds.com/discussion/20223/want-to-make-models-skins-or-sprites)  
- [CounterMap2 CS Mapping site](https://web.archive.org/web/20210509183658/http://countermap2.com/)  
- [Hammer Content Pack](http://www.flat2d.com/hammer.aspx)  
- [EYERONIK'S Mapping Tutorials](http://www.slackiller.com/tutorials/tutorials.htm)  
- [ZHLT - Hammer Compile Tools](http://zhlt.info/) (Down. Web [Archive mirror](https://web.archive.org/web/20170216052912/http://zhlt.info/))  

Legacy Optimization docs:  
- [r_speeds guide](http://www.slackiller.com/tommy14/rspeeds.htm)  
- [hint brush tutorial](http://www.countermap2.com/Tutorials/tutorial0b30.html?id=2)  
- [twhl r_speeds guide](https://twhl.info/wiki/page/Tutorial%3A_R_Speeds)  
- [r_speeds and fps charts](https://web.archive.org/web/20000609203718/http://www.halflife.gamedesign.net:80/resources/fpschart.shtml)  


