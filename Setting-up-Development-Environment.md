This page describes how you can setup your development environment for the mod, allowing you to properly build the mod and utilize file patching. This page was originally written by the [ACE 3 team](https://github.com/acemod/ACE3) and has been adapted for BC.


## 1. Requirements

- Arma 3
- A proper installation of the Arma 3 Tools (available on Steam)
- A properly setup P-drive
- Run ArmA 3 and Arma 3 Tools directly from steam once to install registry entries (and again after every update)
- Python 3.x, available [here](http://www.python.org)
- The following Mikero Tools (available [here](https://dev.withsix.com/projects/mikero-pbodll/files)): DePBO, DeOgg, Rapify, MakePBO, PBOProject
- A properly setup PATH variable (containing Python, the Mikero tools and git)


## 2. Getting the files

To actually get the mod's source code on your machine, it is recommended that you use [Git](https://git-scm.com/). Tutorials for this are all around the web, and it allows you to track your changes and easily update your local copy. If you don't want to figure out how to use the Git command-line you can use [GitHub Desktop](https://desktop.github.com/).

If you just want to create a quick and dirty build, you can also directly download the source code using the "Download ZIP" button on the front page of the GitHub repo.


## 3. Initial Setup

After ensuring that you have installed all requirements, execute the `setup.py` script found in the `tools` folder. This will do most of the heavy lifting for you, create the links you need and copy the required CBA code to the proper place. Please note that these links are tied to the location of your project source code, so make sure that the project folder is where you want it to be. We recommend that you store the project on your P-drive.

### 3.1 Manual Setup

Should the script fail, here is how you create the required links manually:

First, to set up the links, create `y` folders both in your Arma 3 directory and on your P-drive. Then run the following commands as admin, replacing the text in brackets with the appropriate paths:

Windows 8:

```sh
mklink /D /J "[Arma 3 installation folder]\y\bc" "[location of the project files]"
mklink /D /J "P:\y\bc" "[location of the project files]"
```

Windows 7 and Vista:

```sh
mklink /D "[Arma 3 installation folder]\y\bc" "[location of the project files]"
mklink /D "P:\y\bc" "[location of the project files]"
```

Then, copy the `cba` folder from the `tools` folder to `P:\x\cba`. Create the `x` folder if needed. That folder contains the parts of the CBA source code that are required for the macros to work.


## 4. Creating a Test Build

To create a development build to test changes or to debug something, run the `build.py` file in the `tools` folder. This will populate the `addons` folder with binarized PBOs. These PBOs still point to the source files in their respective folders however, which allows you to use [file patching](#file-patching).

This also means that you cannot distribute this build to others.

To start the game using this build, you can use the following modline:

```sh
-mod=@cba_a3;y\bc
```


## 5. Creating a Release Build

To create a complete build of the mod that you can use without the source files, run the `make.py` file in the `tools` folder. This will populate the `release` folder with binarized PBOs that you can redistribute. These handle like those of any other mod.


## 6. File Patching

File Patching allows you to change the files in an addon while the game is running, requiring only a restart of the mission. This makes it great for debugging, as it cuts down the time required between tests. Note that this only works with PBOs created using MakePBO, as outlined in [Creating a Test Build](#creating-a-test-build).

### 6.1 Disabling CBA Function Caching

By default CBA caches a compiled version of functions to reduce mission load times. This interferes with file patching. There are three ways to disable function caching:

- Load `cba_cache_disable.pbo` (included in CBA's optional folder)
- Add the following to your test missions description.ext:

```cpp
class CfgSettings {
    class CBA {
        class Caching {
            compile = 0;
            xeh = 0;
            functions = 0;
        };
    };
};
```

- To only disable caching for a single module, hence greatly improving mission restart time, add the following line to the `script_component.hpp` file of said module:

```cpp
#define DISABLE_COMPILE_CACHE
```

### 6.2 Running Arma 3 with File Patching Enabled

Starting from version 1.50, Arma 3 was changed to disable file patching by default, making the feature opt-in. To execute the game with file patching enabled add the `-filePatching` flag to the command line.

### 6.3 Restrictions of File Patching

Files must exist in the built PBOs for file patching to work. If you create a new file you must rebuild the PBO or Arma will not find it in your file paths.

Configs are not patched during run time, only at load time. You do not have have to rebuild a PBO to make config changes, just restart Arma. You can get around this though if you are on the dev branch of Arma 3 and running the diagnostic exe. That includes `diag_mergeConfig` which takes a full system path (as in `p:\y\bc\addons\my_module\config.cpp`) and allows you selectivly reload config files.

If you need to add/remove files, then you'll need to run build.py again without the game running, and restart. That is all that is required to add new files to then further use in testing.