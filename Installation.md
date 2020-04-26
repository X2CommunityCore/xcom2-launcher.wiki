The first step is (obviously) to [download the desired release](https://github.com/X2CommunityCore/xcom2-launcher/releases). There should be a zip archive available from the "Assets", just below the release notes.

## General procedure

If you are installing AML for the first time or you want to have a "fresh" installation:

* Extract **all files** from the ZIP archive into a folder of your choice. The only restriction is, that AML requires a **folder with write access**. The safest option is, to create a folder on your Desktop. **Avoid system folders** like `c:\Program Files\` or `c:\Windows`.
* There is no installer. You can just start the "XCOM2 Launcher" application (`XCOM2 Launcher.exe`).

## Updating an existing version

If you are already using AML and want to update you existing version to a new version:

* Extract **all files** from the ZIP archive into the existing AML folder and make sure that you **overwrite all existing files**.
* If you copy files from one AML folder to another (instead of extracting a fresh archive), be careful that you do not accidentally overwrite the `settings.json` file that contains your most up to date AML configuration.

## Using multiple versions alternately

If you decide to try out a new version before overwriting your old installation **(recommended for alpha/beta releases)**:

* Perform the steps as you would for a fresh installation.
* If you want to try and run the new version with your existing configuration, copy the file `settings.json` from your existing version to the new folder.
* As the settings file resides locally in each AML folder, changes are obviously not synchronized between different AML installations.