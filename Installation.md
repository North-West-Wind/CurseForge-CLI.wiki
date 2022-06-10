# Downloading
## From GitHub
You can download a compiled version of the program from the [release page](https://github.com/North-West-Wind/CurseForge-CLI/releases).

## Compiling From Source
You may also compile the program from source with the following instructions.
1. Check if you have `git` installed. If it is not installed, download the repository as a ZIP and extract it to preferred directory, else, run the following command:
```bash
git clone https://github.com/North-West-Wind/CurseForge-CLI.git
```
2. Import the cloned repository with IntelliJ IDEA.
3. Once the import is finished, click on `Build` on the toolbar, and select `Build Artifacts`.
4. A window should show up. Select `Build` on the pop-up window.
5. Go to `{repo_dir}/out/artifacts/curseforge-cli/`. You will find the compiled JAR file there.

# Installing
CurseForge CLI requires no installation. It stores data in the directory where it is run.

However, if you really want to, you can add the directory to your PATH environment variable. Then, you can run `curseforge` instead of `./curseforge`.

# Running
If you obtain the program from the release ZIP, you will find yourself 3 files:
- curseforge-cli.jar
- curseforge.bat
- curseforge

`curseforge-cli.jar` is the main program.
`curseforge.bat` and `curseforge` are wrappers of the JAR file. When running on Windows, use the `.bat` file. When running on Linux, use the other one.