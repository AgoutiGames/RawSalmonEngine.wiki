Well, the first point when starting it will probably be:

## Setting up you project

There are a couple of different ways how you can use the engine.

### *Linking a release*

This is probably the most intuitive way of starting out. Grabbing a .so or .dll file from the [most recent release](https://github.com/AgoutiGames/RawSalmonEngine/releases), link them with your C++ project in an IDE of your choice, and use the [public headers](https://github.com/AgoutiGames/RawSalmonEngine/tree/master/include). This sure can be a recommended way some time in the future, but at the moment the chance is quite big that you'll miss at least one feature for your game which you can't just easily add from the game code side.

### *Use as a submodule*

This means embedding this repository somehow into your build chain, preferably via cmake. But do not fret. The [SalmonEngine](https://github.com/AgoutiGames/SalmonEngine) repository is just set up right for you to start out. Just throw out all source you don't need/want.

### Use the [SalmonEngine](https://github.com/AgoutiGames/SalmonEngine) as a template

This is the **preferred** and **easiest** way of using the engine for making games. Start out your game project via [this link](https://github.com/AgoutiGames/SalmonEngine/generate) and it's set up with all the needed files.  Due to some Github bug (I think) a needed submodule may be missing. All you need to do is execute inside your repository directory:

    $ git submodule add https://github.com/AgoutiGames/RawSalmonEngine salmon
    $ git submodule update --init --recursive

Also don't forget to always clone your repo by using

    $ git clone https://blablabla --recurse-submodules

Otherwise the RawSalmonEngine submodule isn't in place and your build will fail. Finally building the project is easy. Create a build directory inside your project and execute from within:

    $ cmake ..

This generates an executable inside the build folder which you can run. You probably want to generate project files for your IDE. This is done by adding:

    -G "CodeBlocks - Unix Makefiles" or

for example. You can look up other generators [here](https://cmake.org/cmake/help/v3.17/manual/cmake-generators.7.html#ide-build-tool-generators). By default a debug build is generated but you can force a Release build by adding 

    -DCMAKE_BUILD_TYPE=Release

## Adding you own source code

If you choose to ignore the "wrapper code" coming from the SalmonEngines src directory, just read the documentation of the public headers carefully and don't forget to add your own source files to the [CMakeLists.txt](https://github.com/AgoutiGames/SalmonEngine/blob/master/CMakeLists.txt) so they actually get compiled.

If you use the SalmonEngine code, most of your game building will be adding [character](https://github.com/AgoutiGames/SalmonEngine/tree/master/src/characters) and [scene](https://github.com/AgoutiGames/SalmonEngine/tree/master/src/scenes) classes. This is easily achieved by executing the [generate_new_...py](https://github.com/AgoutiGames/SalmonEngine/blob/master/src/characters/generate_new_character.py) python3 scripts which generate and set up a new header and source with your chosen class name for you from the template.hpp and template.cpp files. Modify the init() and update() functions to your liking, maybe add some other member functions, add them to the [CMakeLists.txt](https://github.com/AgoutiGames/SalmonEngine/blob/master/CMakeLists.txt) and you're done.
