A collection of questions that frequently come up on our [Discord channel](https://discord.gg/QHSVGRn).

***

### How and where do I report a bug/issue?
If you encounter a bug or any other issue, please consider [reporting it here](https://github.com/X2CommunityCore/xcom2-launcher/issues) if no similar issue already exists. Please consider attaching the `AML.log` and the `settings.json` files to the issue report. Those files are located directly in the AML folder and can really help us to narrow down problems.

### I downloaded the ZIP Archive but there is no application (.exe) file

You probably downloaded the wrong archive (containing the source code only). Go to the [Release page](https://github.com/X2CommunityCore/xcom2-launcher/releases/latest) and scroll down to the section named "Assets". Download the file named similar to `XCOM2_AlternativeModLauncher.zip`. 

Take a look at the [installation instructions](https://github.com/X2CommunityCore/xcom2-launcher/wiki/Installation) for additional information.

### How can I launch AML by clicking on "Play" on Steam?

Simply add the following line to the game's launch options

`"C:\path\to\launcher\XCOM 2 Launcher.exe" %command%`

### Is there a way to use AML without Steam?

Yes, there is an unofficial workaround. **Obviously, all Steam related AML functions won't work properly. Most of the Steam requests will "fail" silently, without any indication that something went "wrong".** Other than that, AML should work just fine and without complaining that it requires steam to start.

There is a project that emulates the Steam interface. 

1. Download [Goldberg_Lan_Steam_Emu_master--25d53b65.zip](https://gitlab.com/Mr_Goldberg/goldberg_emulator/-/jobs/594529993/artifacts/download) (this release has been quick-tested with AML and seems to work).
2. Close AML.
3. Extract the **steam_api64.dll** from the ZIP and overwrite the file in the AML folder with it.
4. Start AML and test if it works.