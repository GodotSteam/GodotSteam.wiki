These steps most likely will not work correctly as the branch is still under development.  I will attempt re-writing the whole thing once Godot 4 is released.

***

### 1. Preparing

- Create a new folder and call it **_GDNative_** (or whatever you want).
-Download this repository.
	- Unpack this repo and place it inside the **_GDNative_** folder.
		- I usually rename it **_GodotSteam_** for the sake of ease.
- [Download the Steamworks SDK](https://partner.steamgames.com); this requires a Steam developer account.
	- Unpack the Steamworks SDK then copy the **_public_** and **_redistributable_bin_** to the **_/include/sdk_** folder in the unpacked repo folder.
- [Download the Godot 3.3.2 source](https://github.com/godotengine/godot), if you do not have it already.
	- Unpack it and place it **_GDNative_** folder.
- Download the CPP bindings and Godot headers.
	- Unpack both **_cpp_bindings_** and **_godot_header_** into the **_GDNative_** folder.
	- Alternatively, you can just use these commands inside the **_GDNative_** folder to clone them:
		```
		git clone https://github.com/GodotNativeTools/cpp_bindings
		git clone https://github.com/GodotNativeTools/godot_headers
		```

#### Alternate Preparation Option
- [Downloading pre-compiled versions of the GodotSteam editor and template.](https://github.com/Gramps/GodotSteam/releases)
- [Download the Steamworks SDK.](https://partner.steamgames.com)

Once you have the pre-compiles and Steamworks SDK, skip ahead to Step 5 in this tutorial.

***

### 2. Compiling Bindings

CD into the **_cpp_bindings_** folder and compile the bindings (make sure your slashes are OS appropriate):
```
scons godotbinpath="../<your binary>" headers="../godot_headers" platform=<your platform> generate_bindings=yes
```

Once this is finished, copy the resulting file from the **_cpp_bindings/bin_** folder to the **_cpp_bindings/lib_** folder.

***

### 3. Folder Layout

You should end up with a GDNative folder that looks something like this:
```
Godot_v3.3.2-stable_x11.64 (or whatever your binary is for your platform)
cpp_bindings/
--- bin/*
--- lib/* (this should contain your compiled cpp_bindings)
--- src/*
--- binding_generator.py
--- binding_generator.pyc
--- godot_api.json
--- LICENSE
--- Makefile
--- README.md
--- SConstruct
godot_headers/
--- arvr/*
--- gdnative/*
--- images/*
--- nativescript/*
--- pluginscript/*
--- gdnative_api.json
--- gdnative_ap_struct.gen.h
--- LICENSE
--- README.md
GodotSteam/
--- include/
--- --- sdk/
--- --- --- public/steam/*
--- --- --- redistributable_bin/*
--- --- godotsteam.h
--- lib/
--- src/
--- --- godotsteam.cpp
--- --- init.cpp
--- SConstruct
--- README.md
--- LICENSE.txt
```

***

### 4. Compile It
Windows users, follow these steps for Visual Studio (big thanks to willnationsdev):
- Create a new Visual Studio project.
- Name it **_GDNative_** and make sure it DOES NOT create a directory.
	- Uncheck the box here.
- Select the **_GDNative_** folder we were working in.
- Choose **_Win32 Desktop Wizard_** template.
- Select options for both a **_dynamic library (.dll)_** and an **_empty project_**.
- Things should look like this:
```
GDNative -cpp_bindings -godot_headers -lib -GDNative --.vs --GDNative.sln --GDNative.vcxproj --GDNative.vcsproj.filters -src
```
- Make sure you have a debug, x64 configuration for the solution.
	- The options are located in the toolbar at the top left.
- Go to **_Project > GDNative Properties_** to open the project properties.
- Ensure you are on the **_x64 Debug_** configurations at the top and make these changes:
	- VC++ Directories > Include Directories. Add 'GDNative\cpp_bindings\include', 'GDNative\cpp_bindings\include\core', and 'GDNative\godot_headers' to the list.
	- VC++ Directories > Library Directories. Add 'GDNative\GodotSteam\lib'.
	- VC++ Directories > Source Directories. Add 'GDNative\GodotSteam\src'.
	- C/C++ > Linker > System. Subsystem = "Console (/SUBSYSTEM:CONSOLE)"
	- C/C++ > Linker > Input. Add **_cpp_bindings.windows.64.lib_** to the Additional Dependencies parameter.
- Click on **_Apply_** and then **_Save_**.
- Now build the solution.
- Alternatively, you can also run the following in the VS Command Prompt:
```
scons platform=windows
```

Linux and Mac users, follow these steps:
- Simply CD into the **_GodotSteam_** folder and run:
```
scons platform=<your platform>
```
- You can enter the bit architecture with **_bits_** or **_b_** arguments or not. There is a fallback to automatically find this. However, I recommend you use one.

***

### 5. Adding It To Your Project
Copy the resulting file into your game project folder and matching Steam API file; preferably the root folder.
- For Windows, you want **_godotsteam.windows.dll_** and **_steam_api.dll_** or **_steam_api64.dll_**.
- For Linux, you want **_libgodotsteam.linux.so_** and **_libsteam_api.so_**.
- For Mac, you want **_libgodotsteam.osx.dylib_** and **_libsteam_api.dylib_**.

In a text editor, create a file called **_godotsteam.gdnlib_** (this may need to be renamed as such if using Windows). Place the following inside this file and save it in the root of your project (game) folder:
```
[general]
singleton=false
load_once=true
symbol_prefix="godot_"
reloadable=true
[entry]
(read below)
[dependencies]
(read below)
```

If using Windows enter either of these pairs (do not put both 32 and 64 lines unless including all files):
```
[entry]
Windows.32="res://godotsteam.windows.32.dll"
(or)
Windows.64="res://godotsteam.windows.64.dll"
[dependencies]
Windows.32=["res://steam_api.dll"]
(or)
Windows.64=["res://steam_api64.dll"]
```

If using Linux enter either of these pairs (do not put both 32 and 64 lines as Steam does not use separate naming conventions):
```
[entry]
X11.32="res://libgodotsteam.linux.32.so"
(or)
X11.64="res://libgodotsteam.linux.64.so"
[dependencies]
X11.32=["res://libsteam_api.so"]
(or)
X11.64=["res://libsteam_api.so"]
```

To double-check this worked, in your Godot project, open the **_.gdnlib_** file in the **_Inspector_**. It will have the correct data in the GUI editor that pops up in the bottom panel.

In the Script Editor, cerate a new script.
- Set the type as NativeScript.
- Set the Inherits as Reference.
- Set the class as Steam.
- Set the filename as godotsteam.gdns.
- Hit create to save it.

Open the new **_godotsteam.gdns_** file in the **_Inspector_**.
- It will have a null GDNativeLibrary field.
- Click the arrow and select Load to add the godotsteam.gdnlib file.
- Click the save icon in the Inspector.

Create a new scene in your game project.
- Add a Node node with a built-in GDScript as the script.
- Add the following code:
```
extends Node
onready var Steam = preload("godotsteam.gdns").new()
func _ready():
	Steam.steamInit()
```

Save the scene as **_godotsteam.tscn_** and place it where ever you want.

***

### 6. Adding Singleton

Go to **_Project > Project Settings_** then click on **_Autoload_**. Add your **_godotsteam.tscn_** as a singleton, with the node name of **_godotsteam_**. Done!
***

### 7. Use It

Now you should be able to call functions from GodotSteam like you would normally with the GodotSteam module. They will, however, have to be added to your script in the godotsteam.tscn like this:
```
name = Steam.getPersonaName()
country = Steam.getIPCountry()
running = Steam.isSteamRunning()
func setAchievement(achieve):
	Steam.setAchievement(achieve)
```

These can then be called in any other script (since godotsteam.tscn is a singleton) like this:
```
print(godosteam.name)
print(godotsteam.country)
if godotsteam.running:
	runFunction()
godotsteam.setAchievement(achieve)
```

***

### A New How-To Soon

As I mentioned at the beginning, this whole process may not work anymore and I probably won't get around to revisiting it until Godot 4.0 comes out.  I found GDNative to actually be more work than just compiling the module version of GodotSteam or just using pre-compiles, so I highly recommend either of those two instead.  At least, for now.  After this is rebuilt and working reliably, I will probably add GodotSteam to the Asset Library in Godot Engine for folks.
