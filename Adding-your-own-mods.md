The lstwoMODS installer has a section for installing additional mods, to which you can add your own mods.

This only works for mods that are on GitHub.

# Step 1: Fork the repository

First you will need to fork this repo so you can add files to it and later create a pull request.

# Step 2: Add your mod

In the `/data/games/` directory you can find all the games lstwoMODS currently supports as directories. In a games directory there's another directory called `mods`. This is where additional mods go. If you want your mod to only be used as a dependency for other mods, add it to the hidden directory so it won't show up in the dropdown and will only be downloaded if other mods require it.

Create a new `.json` file with a unique name that will serve as your mod's id, usually by the format `<your username>.<mod id>.json`.
This file should contain the following content:

```json
{
    "mod_name": "",
    "repo_owner": "",
    "repo_name": "",
    "file_filter": [],
    "process_file": "",
    "dependencies": []
}
```

# Step 3: Fill out the `.json` file

Fill out the file created above with the following information:

`mod_name`*: Your mod's display name

`repo_owner`*: The GitHub username of the owner of your mod's repository

`repo_name`*: The name of your mod's GitHub repository

`file_filter`*: Filters for files to download / not to download from the releases. This array should contain strings. For example, adding "win_x64" will only download files with "win_x64" in the name. Adding "?win_x86" will only download files that don't contain "win_x86". You can add as many as you want.

`process_file`*: This is the name of a batch file, without extension, that is run for every downloaded file to move it to the appropriate place such as the plugins folder. These files are contained in the `/data/batch/` folder. For example if all the files from my release just have to be moved to the game's plugins folder, I will add `MoveToPlugins` which is the name of a batch file that does exactly this. If there's no batch file that does what you need you can create a new one.

`dependencies`*: This contains all the ids (file names of their `.json` file without extension) of the mods your mod requires. These mods will have to also be added to either the `all` directory or the same game's directory just like this one.

`specific_tag`: If you don't want the installer to use the latest release, you can instead use a specific tag that will be downloaded instead.

_Fields marked with * are required (arrays can also just be empty)_

# Step 4: Create a pull request

Create a pull request to add your mod's `.json` (and maybe batch) files to the main repo.