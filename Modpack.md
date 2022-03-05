To manage modpacks, we will use the `modpack` command.

# Installing Modpacks
In order to install modpacks, the subcommand `install` will be used. The usage is as followed:
```bash
./curseforge modpack install <ID> [FileID]
```
The ID parameter is the ID of the modpack. You can copy the ID from the modpack's CurseForge page.
The FileID is an optional parameter of one of the ZIP files of the modpack. It is used to 
For example, to install [Sky Farm v1.3.5](https://www.curseforge.com/minecraft/modpacks/sky-farm-1-16/files/3636191), run:
```bash
./curseforge modpack install 476089 3636191
```
