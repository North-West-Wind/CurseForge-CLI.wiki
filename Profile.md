This program can also be used by modpack developers.

# Creating Profiles
To create a new modpack profile, run the following command:
```bash
./curseforge profile create
```
The program will then ask you several questions, including the name, mod loader, mod version and Minecraft version.
Answer each of them to create the profile.

# Deleting Profiles
Although you can just straight up delete the folder, you may also delete with command:
```bash
./curseforge profile delete <name>
```
The `name` is the name of the profile folder. Because you have to check the profile folder name, you might just delete it manually as well.

# Adding Mods
To add mods to your profile, use this command:
```bash
./curseforge profile add <name> <ID>
```
The `name` is the name of the profile folder.  
The `ID` parameter can be multiple IDs. These should be mod IDs copied from CurseForge.

# Removing Mods
To remove mods from your profile, you can either use this command or just delete the file:
```bash
./curseforge profile remove <name> <ID>
```
The parameters are same as `profile add`.

# Updating Mods
Mods have frequent updates. Use this command:
```bash
./curseforge profile update <name> [ID]
```
The `name` is the name of the profile folder.  
The `ID` optional parameter can be multiple IDs. If it is omitted, the program will check update of every mod, else, the mods will be updated.

# Importing Modpacks
To facilitate migration from original CurseForge app to CurseForge CLI, the `import` command is made:
```bash
./curseforge profile import <path>
```
The `path` parameter is the local path to the modpack's ZIP file.
