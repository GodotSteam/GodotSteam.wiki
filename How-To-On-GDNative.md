### 1. Preparing
- Download the GodotSteam GDNative repository and unpack it.
- Download and unpack the Steamworks SDK.
- Download and unpack the Godot Engine 3.0 binary.
- Download the GDNative starter pack.

### 2a. Compiling Bindings
- **Recommended you compile the bindings** as the GDNative Starter kit may not be up to date.
    - Download the CPP bindings and Godot headers.
    - Follow their instructions for proper layout, you may need to change the Scon file to the right directories
    - Compile the core first:
      ````
      scons platform=[your platform] target=core
      The compile the bindings:
      scons platform=[your platform] target=bindings generate_bindings=yes
      ````
### 2b. Using Starter Kit
- **Alternately,** download the GDNative Starter kit.
- Unpack the starter kit into your project's root folder or place the bindings into your lib/ folder, depending on which previous step you took.
- Unpack the Steamworks SDK then copy the public and redistributable_bin** to /include/sdk folder.
- Unpack this repo and place it into your project's root folder.
  - Allow the folders to merge.
  - Nothing should overwrite unless you are updating to a new version of this repo.

### 3. Fold Layout
- You should end up with a project folder that looks something like this:
````
    include/godot/*
    include/godot_cpp/*
    include/godot_cpp/core/*
    include/sdk/public/steam/*include/sdk/redistributable_bin/*
    include/godot.h
    lib/godot.windows.opt.tools.64.lib
    lib/godot_cpp_bindings.lib
    lib/godot_cpp_core.lib
    lib/godotsteam.tres
    lib/libgodot_cpp_bindings.so (for Linux)
    lib/libgodot_cpp_core.so (for Linux)
    lib/godot_cpp_bindings.dll (for Windows)
    lib/godot_cpp_core.dll (for Windows)
    lib/steam.tscn
    src/godotsteam.cpp
    src/init.cpp
    src/SConstruct
````

### 4. Compile It
- Navigate to the src directory in your project and run:
````
    scons platform=[your platform]
````
- You can enter the bit architecture with **bits** or **b** arguments or not. There is a fallback to automatically find this. However, I recommend you use one.

### 5. Use Pre-Made Steam.TSCN File (optional)
- **OPTIONAL:** if you choose not to use the included steam.tscn file, follow these steps. Otherwise, continue on to the next section.

    - Create a new scene with one node as a, well, Node.
        - Name it Steam.
        - Save the scene as steam.tscn in your project.
        - On Inspector tab for this node, select a new script.
        - Name it Steam.
        - Set language as Native.
        - Set path: built-in script to On.
        - Press create.
    - Under newly created script settings in Inspector tab.
        - Click next to Library and select New GDNativeLibrary.
        - Click the right arrow and it should show a list of platforms.
        - Select the platforms you built for.
           -  You could dump multiple platform files (SO, DLL, Dylib) into your folder to select more than one.
        - For each selected platform, link the right file by clicking the folder icon next to them.
           - Example: x11 would link libgodotsteam.so, Windows would link godotsteam.dll, Mac would link libgodotsteam.dylib
        - Then press the save icon and save this as godotsteam.tres in your lib folder.

### 6. Adding Singleton
- The last step after doing the above optional steps or just using the supplied steam.tscn file in /lib.

    - Add the steam.tscn to your project as a singelton in the AutoLoad section under Project Settings.
    - Done!

### 7. Use It
- Now you should be able to call functions from GodotSteam like you would normally with the GodotSteam module:
````
    steam.steamInit()
    steam.getIPCountry()
    steam.isSteamRunning()
````
