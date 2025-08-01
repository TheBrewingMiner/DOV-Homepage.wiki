Folder structure matters! Like for any datapack, files are organized in a specific way so that the game can read the files within and parse them correctly. With DOV, there are two paths to understand.
Each image below is from the examples contained within the homepage and modloader-specific repositories.

### 1: Ore Veins

Ore vein files will go into the normal "worldgen" folder in the subdirectory "ore_vein" like so:

<img width="417" height="199" alt="FS1" src="https://github.com/user-attachments/assets/a3da77ee-d5fb-40af-933d-b945b6d276ed" />

Which means anywhere in paths such as ```<Pack Name>/data/<namespace>/worldgen/ore_vein/*``` will be parsed for ore veins.
This includes subpaths, as shown below:

<img width="359" height="89" alt="FS2" src="https://github.com/user-attachments/assets/e9ddab4e-338e-49c7-8ea2-1b81b57ef208" />

### 2: Global Config:

The global config is for more technical use. While you _can_ put more than one config via any namespace and/or name, it is much more reliable and **supported** to place them in the following path:

<img width="418" height="90" alt="FS3" src="https://github.com/user-attachments/assets/a293c895-99ef-429d-bd83-0174c70897b3" />

That is, it should **ALWAYS** be under the "dynamic_veins" namespace and **ALWAYS** be named "settings." Otherwise, you may experience unexpected results!

Again, that is ```<Pack Name>/data/dynamic_veins/config/vein_settings/settings.json```.

Yes, it is quite a verbose path for just one file to exist in. That is intentional and by design. It is intended to promote conscious use of the path.

## Pack Priority

Datapacks are enabled with a priority system. If a file exists with the same namespace and path as another, the one loaded with higher priority will be the one to load, leaving the other one ignored. This is the reason why the configs should always be in the same namespace and path with the same name, and is integral to using the correct config per world.


## Noise Settings

Ore veins, by default, are only enabled in the ```noise_settings``` file for the Overworld, and disabled for the Nether and End. If you make veins that are meant to generate in any of these dimensions, you must also set ```ore_veins_enabled``` to true in the respective ```noise_settings``` file. This includes any custom dimension that uses and is compatible with vanilla Minecraft's worldgen pipeline.


