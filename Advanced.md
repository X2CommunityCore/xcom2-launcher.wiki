## Content

* [Resolving duplicates](#duplicate-id-workaround)

***

## Resolving duplicates (released in v1.4-alpha) <a name="duplicate-id-workaround"/>

AML provides a feature that aims to work around limitations, when having multiple mods that share the same mod ID. As this is an experimental feature and you should know what you are doing when using it, it is disabled by default. You can enable it from the settings dialog.

**Why would I need this?**

In some cases, it can be useful to have different versions of the same mod "installed" at the same time. For example, when testing a beta version from the workshop.
However, it is not possible to individually enable/disable mods that have the same mod ID, because the ID is the only criteria that is evaluated when XCOM checks if a mod should be loaded.

**How does it work?**

Using the mod lists context menu, you can select one mod from a group of duplicates as the primary duplicate by clicking _Preferred duplicate_. AML will then "disable" the other mods, by renaming the .XComMod files to .XComMod-disabled. This should prevent XCOM from loading those mods. 

![](https://user-images.githubusercontent.com/936992/74284314-bdb26280-4d23-11ea-86e5-8aaa5063439a.png)

After selecting a primary duplicate, the mod state of all related duplicates changes accordingly. You can restore everything to normal by selecting "Restore duplicates", which will re-enabled all mods of the respective group.

![](https://user-images.githubusercontent.com/936992/74284323-bf7c2600-4d23-11ea-902e-239fccddcb10.png)