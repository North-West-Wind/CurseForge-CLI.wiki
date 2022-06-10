To manage modpacks, we will use the `modpack` command.

# Installing Modpacks
In order to install modpacks, the subcommand `install` will be used. The usage is as followed:
```bash
./curseforge modpack install <ID[_FileID]>
```
The ID parameter is the ID of the modpack. You can copy the ID from the modpack's CurseForge page.  
The FileID is an optional parameter of one of the ZIP files of the modpack. It is used to 
For example, to install [Sky Farm v1.3.5](https://www.curseforge.com/minecraft/modpacks/sky-farm-1-16/files/3636191) and [Sky Factory Latest Version](https://www.curseforge.com/minecraft/modpacks/skyfactory-4/files/3565683), run:
```bash
./curseforge modpack install 476089_3636191 296062
```
By installing a modpack, CurseForge CLI also generates a profile for the Minecraft Launcher if it is able to find it. However, it is not guaranteed the version of mod loader generated exists on the computer.

# Deleting Modpacks
You can either just straight up delete the folder of the modpack or use this command:
```bash
./curseforge modpack delete <ID|Slug>
```
The ID parameter is the ID of the modpack. You can copy the ID from the modpack's CurseForge page or find it in the name of the folder.  
This command only deletes the folder of the modpack and nothing more. Therefore, you may very well delete the folder yourself.

# Updating Modpacks
To update a modpack, run the following command:
```bash
./curseforge modpack update <ID|Slug>
```
The ID parameter is the ID of the modpack. You can copy the ID from the modpack's CurseForge page or find it in the name of the folder.

### Note
If the modpack is installed with a FileID, the modpack will never update using `modpack update`.

# Repairing Modpacks
Sometimes you mess something up and want to re-install the pack. Use the following command:
```bash
./curseforge modpack repair <ID|Slug>
```
The ID parameter is the ID of the modpack. You can copy the ID from the modpack's CurseForge page or find it in the name of the folder.  
This command is basically the same as update, but it deletes every single mod when re-installing.

# Modpack List
You can find out the modpacks you have installed with this command:
```bash
./curseforge modpack list
```
This command shows the modpack names, versions and IDs.

# Converting Modpack
Some users may want to convert installed modpack into profile to further develop them. If so, use this command:
```bash
./curseforge modpack convert <ID|Slug>