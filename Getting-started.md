In the steps below, you should substitute the example path `D:\macroquest` for your actual macroquest root folder.

## 1. MacroQuest
A recent enough MacroQuest build (Nov 9, 2023 release or newer), from [MacroQuest releases](https://github.com/macroquest/macroquest/releases) and required dependencies for it (https://aka.ms/vs/17/release/vc_redist.x86.exe).

Make sure MacroQuest is started before proceeding.

## 2. Meshes (optional)
Meshes for MQ2Nav. Can be downloaded from https://mqmesh.com/ and should be extracted to `D:\macroquest\resources\MQ2Nav`.

Hint: You can skip this step by forcing the use of MQ2AdvPath instead by setting the server config in `D:\macroquest\config\efyran\server__Server Settings.lua` to `followMode = "MQ2AdvPath"`.

## 3. EQBC

Right-click the MacroQuest systray icon and `Start EQBC Server`.

## 4. efyran
Download from https://github.com/martinlindhe/efyran/releases

Extract the downloaded zip into `D:\macroquest\lua`, so that efyran is a sub-folder (`D:\macroquest\lua\efyran`).

Now you are ready to run efyran!

## 5. Launching
In-game, load efyran with `/lua run efyran`

![efyran_started](https://github.com/martinlindhe/efyran/assets/181531/2063ea32-50da-4ca3-8b83-9d75a34be18d)

An initial config file for the current character will be created in `D:\macroquest\config\efyran\server_class_character.lua`.
You may want to start by looking over this config file.

You can find class-specific config examples and more information in the following pages:

[Bard](SettingsBard)
[Cleric](SettingsCleric)
[Paladin](SettingsPaladin)
[Rogue](SettingsRogue)
[Wizard](SettingsWizard)

## 6. Moving around

Add some socials to simplify control:

```
/hotbutton FOLLOW 18 /followon
/hotbutton STOP 18 /followoff
/hotbutton KILL 13 /assiston
/hotbutton BACKOFF 18 /backoff
```

See [Command Reference](https://github.com/martinlindhe/efyran/wiki/Command-Reference) for more commands.
