When it comes to any mod (big or small) they must be compiled in order to be used by Tmodloader. The following page shows exactly how to compile this mod like every other Tmodloader mod. If you are already familiar how to compile a mod through visual studio then this step can be skipped.

**NOTE!!!!**

This mod uses BepInEx publicizer, which means it CANNOT be compiled through tmodloader and requires to be compiled through an API such as visual studio due to tmodloader not having support for custom .csproj file settings.

## Compiling the Library

***

Due to ModLiquidLib being in a very early alpha stage, the mod is not available on the Tmodloader workshop at this point in time. Despite not being developed enough to have beta releases on the workshop, it is stable enough for modders or play testeres to use alongside other mods using this library as a dependency.

This shows how to turn the code in this Github repository into a .tmod file that can be loaded from the in-game mod menu.

### Downloading the source

When compiling the mod, you'll need to download all the code to be able to turn it into a working mod. There are two methods of downloading the source code onto your pc.

#### For players or mod developers looking to use this mod alongside another, 
the source can be downloaded from the Github website itself.

Firstly, go to the main '``<> Code``' page at https://github.com/Lion8cake/ModLiquidLib

Secondly navigate to the green '``<> Code``' button on the top right side above the source itself.
![image](https://github.com/user-attachments/assets/9d614007-61d0-4616-a95c-8715c9052382)

Clicking on this button should dropdown with some options, the option wanted here is the ``Download Zip`` button. This will download a zip file containing all the code from the source. (NOTE!!! DO NOT DOWNLOAD CODE FROM SOURCES YOU DO NOT TRUST, ALWAYS MAKE SURE THEY ARE TRUSTWORTHY BEFORE DOWNLOADING)

![image](https://github.com/user-attachments/assets/4e29b664-bc84-4e3b-a051-464b98552bbf)

Thirdly, once the zip file is downloaded, find the file in your folders and open it. Inside the zip file you should find a folder called ``ModLiquidLib-main``, copy or cut this folder and paste it in your ``ModSources`` folder in tmodloader's files. Usually this is found at: 

``C:\Users\{your user here}\Documents\My Games\Terraria\tModLoader\ModSources`` 

or 

``C:\Users\{your user here}\OneDrive\Documents\My Games\Terraria\tModLoader\ModSources`` (it is recomended that you disable OneDrive as it can mess with tmodloader files and cause tmodloader to be unable to access files).

Keep in mind for some tmodloader betas/previews or if you have these files somewhere else, you should paste this folder in that directory.
If the ``ModSources`` folder does not exist, create a new folder with that name.

Once pasted in rename the folder from ``ModLiquidLib-main`` to ``ModLiquidLib`` (This is so that the folder is correctly identifiable by visual studio).

Lastly, make sure that there is no additional extra folders between ``ModSources`` and the ``ModLiquidLib`` folder containing the (.cs/c#) code files. If you directly extract the ModLiquidLib zip folder, then there will be an extra folder inside. (For example: ``ModSources/ModLiquidLib/ModLiquidLib`` isn't wanted, we want ``ModSources/ModLiquidLib``) 

#### For mod developers looking to contribute to ModLiquid Library,
the source should be downloaded from your own forked version of this github repository. This will allow you to make edits to your own personal copy of ModLiquidLib and then be able to Pull Request those changes to this github page.