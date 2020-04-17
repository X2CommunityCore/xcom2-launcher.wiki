## Content

* [Resolving duplicates](#duplicate-id-workaround)
* [Cleaning mods](#clean-mods)

***

## Resolving duplicates (v1.4) <a name="duplicate-id-workaround"/>

AML provides a feature that aims to work around limitations, when having multiple mods that share the same mod ID. It makes it possible, to have multiple mods with the same mod identifier installed at the same time.  
As this is an experimental feature you should know what you are doing, so it is disabled by default. You can enable it from the [settings dialog](https://github.com/X2CommunityCore/xcom2-launcher/wiki/Getting-started#setup).

**Why would I need this?**

In some cases, it can be useful to have different versions of the same mod "installed" at the same time. A good example is the [Community Highlander BETA](https://steamcommunity.com/sharedfiles/filedetails/?id=1796402257) that is required by some mods, while other mods only depend on the stable CHL release.   
In the past, you would have to uninstall the stable Highlander before using the BETA version. The reason is, that it is not possible to individually enable/disable mods that have the same mod ID, because the ID is the only criteria that is evaluated when XCOM checks if a mod should be loaded.  

It may also be useful for mod developers, when you have a copy of the same mod in two different folders for development purposes.


**How do I use this?**

Using the mod lists context menu, you can select one mod from a group of duplicates as the primary duplicate, by clicking _Preferred duplicate_. AML will then "disable" the other mods that share the same ID.

![](https://user-images.githubusercontent.com/936992/74284314-bdb26280-4d23-11ea-86e5-8aaa5063439a.png)

After selecting a _primary_ duplicate, the mod state of all related duplicates changes to _disabled_ accordingly. You can restore everything to normal by selecting "Restore duplicates", which will re-enabled ALL mods of the respective group.

![](https://user-images.githubusercontent.com/936992/74284323-bf7c2600-4d23-11ea-902e-239fccddcb10.png)

**Summary/Details**

- Makes it possible to have multiple mods with the same mod identifier installed at the same time
- It is implemented by renaming the .XComMod files to .XComMod-disabled. This prevents XCOM from loading those mods. 
- If there is a group of mods that have identical identifiers, one mod can be marked as primary. This will effectively disable the other mod of that group.
- Duplicates can be enabled/disabled using the mod list context menu.
- AML handles (updated/detect etc.) disabled mod information files normally.
- AML indicates which mods are using the workaround by assigning special mod states.

## Cleaning mods <a name="clean-mods"/>

The _Tools->Clean mods..._ function from the main menu can be used to remove unnecessary files from the mod folder.

![Clean mods](https://user-images.githubusercontent.com/936992/74649750-7c391180-5180-11ea-9173-5c55b1afdd4d.png)

**Why would I need this?**

Mods uploaded to the Steam workshop usually contain some files - like uncompiled source code - that aren't required for the mod to work. Usually those files don't take up much disk space, but some of the earlier mods ship 16MB of base game code, which does add up.

**How does it work?**

Technically either the whole `src` folder (_Source files -> All_) or only the `scr/XComGame` sub folder (_Source files -> XComGame_) from the mod folder is deleted.