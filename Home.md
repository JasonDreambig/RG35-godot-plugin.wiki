RG35XX H Exporter — Godot Plugin
You've built a Godot 4.4 editor plugin that makes it easy to package Godot games for the Anbernic RG35XX H — a small handheld retro gaming device running muOS firmware.

What it does:

Without this plugin, getting a Godot game onto the RG35XX H is tedious manual work — wrong resolutions, missing controller mappings, and a finicky file/folder structure the device requires. This plugin automates all of that from inside the Godot editor.

Three main features:

Apply Project Preset — Configures your Godot project with the right 640x480 screen settings for the handheld.
Install Input Preset — Sets up a controller input map pre-wired for the RG35XX H's buttons.
Validate Project — Catches common problems before you try to run it on device.
On export, it auto-generates the exact folder/file bundle that muOS needs to show your game in its Ports menu — including launcher scripts, controller mapping files, and metadata.

How to use it:

Copy the [addons/rg35xxh_exporter/](vscode-webview://0iogoup88lvmdf8eftafjv3grpq8cl54luugi6kftk87ufimsu71/addons/rg35xxh_exporter/) folder into your game project.
Enable it in Godot under Project Settings → Plugins.
Use the new RG35XX H menu in the editor to configure and export.
The repo also includes an input_tester tool — a standalone Godot app you can run on the device itself to verify button mappings work correctly.