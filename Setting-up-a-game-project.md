# Index
* [Goal](#goal)
* [Requirements](#requirements)
* [Cloning the repository](#Cloning-the-repository)
* [If you want to make a VR game](#if-you-want-to-make-a-VR-game-building-openxr)
* [Setting up your CMake project](#setting-up-your-cmake-project)
* [Setting up your main function, and your game!](#setting-up-your-main-function-and-your-game)
    * [Minimal game code](#minimal-game-code)
* [Making the engine aware of your game](#making-the-engine-aware-of-your-game)
* [First build / Importing the project](#first-build--importing-the-project)
    * [Using CMake directly - Visual Studio method](#using-cmake-directly---visual-Studio-method)
    * [Using CLion](#using-clion)
    * [Result](#result)

# Goal
This page will explain how to setup a project to use Carrot as a game engine.

# Requirements
Use Windows. While the engine should not have any Windows-specific code, compilation has not been tested on other platforms, nor with other compilers than MSVC. 

To use Carrot, you will need the following dependencies installed on your computer:
1. CMake 3.19 or higher. Or an IDE that can directly open CMake projects (for instance CLion).
2. `Vulkan`: Graphics API. I currently use the 1.2.170.0 LunarG SDK.
3. `Lua`: LuaJIT and Vanilla Lua are both supported by sol3 (C++ lib for Lua support). I currently use `lua-5.4.2_Win64_vc16_lib` from [LuaBinaries](https://sourceforge.net/projects/luabinaries/files/5.4.2/).

# Cloning the repository
Create a new empty folder and go into it. *This folder will be referred as the "root directory" from now on.*

From inside your root directory, run `git clone --recurse-submodules https://github.com/jglrxavpok/Carrot Engine`. This will clone Carrot inside the Engine/ subdirectory, and also clone all its Git submodules. Without `--recurse-submodules`, you will NOT be able to build.
Depending on your Internet connection, this may take a few minutes.

# If you want to make a VR game: Building OpenXR
If you do not want to make a VR game, you can skip this part. You can always do it later if you change your mind.

Go into `Engine/thirdparty/OpenXR-SDK-Source`. 
Create a subdirectory `build/win64` (replace `win64` by your platform), cd into it and launch `cmake -G "Visual Studio 2019 6" -A x64 ../..` (you can replace `Visual Studio 2019 6` with your generator of choice if you know how to build with it).

If you are on Windows and selected the Visual Studio CMake generator, open the generated solution `OPENXR.sln` inside build/win64 and build via Visual Studio.

# Setting up your CMake project
Create a `CMakeLists.txt` file in your root directory.
Add the 'Engine' subdirectory as a subproject: `add_subdirectory(Engine)`


Here's a minimal example:
```cmake
cmake_minimum_required(VERSION 3.19)
project(Carrot-WikiExample)

set(CMAKE_CXX_STANDARD 20)

add_subdirectory(Engine)
copy_all_resources() # copy your game resources (defined inside 'resources/' next to the binary)

add_executable(Carrot-WikiExample src/main.cpp)
target_include_directories(Carrot-WikiExample PUBLIC src/)
target_link_libraries(Carrot-WikiExample PUBLIC Engine-Base) # link against Carrot engine
```

Here's a longer (but still small) example that I personally use:
```cmake
cmake_minimum_required(VERSION 3.19)
project(Carrot-WikiExample)

set(CMAKE_CXX_STANDARD 20)

if (MSVC)
    add_compile_options("$<$<C_COMPILER_ID:MSVC>:/utf-8>")
    add_compile_options("$<$<CXX_COMPILER_ID:MSVC>:/utf-8>")
endif()

add_subdirectory(Engine)
copy_all_resources() # copy your game resources (defined inside 'resources/' next to the binary)

set(GameSources
        src/main.cpp
        )

set(GameFragmentShaders
        resources/shaders/myshader.fragment.glsl
        )

set(GameVertexShaders
        resources/shaders/myshader.vertex.glsl        
        )

set(GameShaders "")

# compile shaders specific to this game
foreach(shader ${GameFragmentShaders})
    add_spirv_shader(fragment "${CMAKE_SOURCE_DIR}/${shader}" "${CMAKE_SOURCE_DIR}/${shader}.spv")
    set(GameShaders "${GameShaders}" "${shader}.spv")
endforeach()

foreach(shader ${GameVertexShaders})
    add_spirv_shader(vertex "${CMAKE_SOURCE_DIR}/${shader}" "${CMAKE_SOURCE_DIR}/${shader}.spv")
    set(GameShaders "${GameShaders}" "${shader}.spv")
endforeach()

if (CMAKE_BUILD_TYPE STREQUAL "RelWithDebInfo" OR CMAKE_BUILD_TYPE STREQUAL "Release")
    add_compile_definitions(IS_RELEASE_BUILD)
elseif(CMAKE_BUILD_TYPE STREQUAL "Debug")
    add_compile_definitions(IS_DEBUG_BUILD)
endif()

add_executable(Carrot-WikiExample ${GameSources} ${GameShaders})
target_include_directories(Carrot-WikiExample PUBLIC src/)
target_link_libraries(Carrot-WikiExample PUBLIC Engine-Base) # link against Carrot engine
```

# Setting up your main function, and your game!
Create a new `main.cpp` file inside `src/`.

Add these includes at the top of the file:
```c++
#include <engine/Engine.h>
#include <engine/CarrotGame.h>
```

Inside your `int main()` function, you will need to setup the GLFW window, start up the engine and run the main loop:
```c++
int main() {
    glfwInit();

    glfwDefaultWindowHints();
    glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);

    // WINDOW_WIDTH, WINDOW_HEIGHT, and WINDOW_TITLE are constants defined in <engine/constants.h>
    NakedPtr<GLFWwindow> window = glfwCreateWindow(WINDOW_WIDTH, WINDOW_HEIGHT, WINDOW_TITLE, nullptr, nullptr);

    // create new scope, as the destructor requires the window to *not* be terminated at its end
    // otherwise this creates a DEP exception when destroying the surface provided by GLFW
    {
        Carrot::Configuration config;
        config.applicationName = "Carrot-WikiExample";
        config.useRaytracing = false; // Disables RayTracing support inside Carrot, requires a GPU supporting Vulkan Raytracing otherwise. 'true' by default.
        Carrot::Engine engine{window, config};
        engine.run();
    }

    glfwDestroyWindow(window.get());
    glfwTerminate();
    return 0;
}
```
You may think this initialisation is a bit too verbose. And you would be right, this is something that needs to be simplified in the future.

As it is now, the game will not build: you need to define a subclass of Carrot::CarrotGame and tell the engine to use it.

## Minimal game code
Create a new class which will extend `Carrot::CarrotGame`. Here's the minimum you need:
```c++
class WikiExampleGame: public Carrot::CarrotGame {
public:
    explicit WikiExampleGame(Carrot::Engine& engine): Carrot::CarrotGame(engine) {
        // your initialisation code
    }

    void onFrame(Carrot::Render::Context renderContext) override {
        // prepare for rendering
    }

    void tick(double frameTime) override {
        // logic update
    }

    void recordGBufferPass(vk::RenderPass pass, Carrot::Render::Context renderContext,
                           vk::CommandBuffer& commands) override {
        // render to GBuffer
    }

    ~WikiExampleGame() override { 
        // your de-initialisation code
    }
};
```

## Making the engine aware of your game
In *one* `.cpp` file (for instance `src/main.cpp`), add this following function definition:
```c++
void Carrot::Engine::initGame() {
    game = std::make_unique<WikiExampleGame>(*this);
}
```

This will make the engine use your game code.

Full version:
```c++
#include <engine/Engine.h>
#include <engine/CarrotGame.h>

int main() {
    glfwInit();

    glfwDefaultWindowHints();
    glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);

    NakedPtr<GLFWwindow> window = glfwCreateWindow(WINDOW_WIDTH, WINDOW_HEIGHT, WINDOW_TITLE, nullptr, nullptr);

    // create new scope, as the destructor requires the window to *not* be terminated at its end
    // otherwise this creates a DEP exception when destroying the surface provided by GLFW
    {
        Carrot::Configuration config;
        config.applicationName = "Carrot-WikiExample";
        config.useRaytracing = false;
        Carrot::Engine engine{window, config};
        engine.run();
    }

    glfwDestroyWindow(window.get());
    glfwTerminate();
    return 0;
}

class WikiExampleGame: public Carrot::CarrotGame {
public:
    explicit WikiExampleGame(Carrot::Engine& engine): Carrot::CarrotGame(engine) {
        // your initialisation code
    }

    void onFrame(Carrot::Render::Context renderContext) override {
        // prepare for rendering
    }

    void tick(double frameTime) override {
        // logic update
    }

    void recordGBufferPass(vk::RenderPass pass, Carrot::Render::Context renderContext,
                           vk::CommandBuffer& commands) override {
        // render to GBuffer
    }

    ~WikiExampleGame() override {
        // your de-initialisation code
    }
};

void Carrot::Engine::initGame() {
    game = std::make_unique<WikiExampleGame>(*this);
}
```

# First build / Importing the project
Depending on your IDE, your computer and your CMake setup, the first build can take a long time: Carrot uses multiple thirdparty libraries that are built from source.

If you are using CLion, I advise you to look into using JOM to build with multiple cores: [Follow this link for an explanation of how to do it (relevant comment highlighted)](https://youtrack.jetbrains.com/issue/CPP-9006#focus=Comments-27-3553594.0-0)

Visual Studio uses multiple cores by default.

**Note**: With Visual Studio, be aware of where your working directory is! Carrot's CMake setup copies resources inside the build/ folder, but Visual Studio may very well not set it as your working directory. You can change this by opening the properties of your project, going to "Debugging", and changing the value of Working Directory. Using the `$(SolutionDir)` macro works.

## Using CMake directly - Visual Studio method
Create a `build/` folder inside your root directory. Open a command prompt inside the 'build/' folder.
Run the command `cmake -A x64 -G "Visual Studio 16 2019" ..`

You can open the solution `Carrot-WikiExample.sln` with Visual Studio. Set `Carrot-WikiExample` as the startup project, and build.

## Using CLion
Open your `CMakeLists.txt` file as a project.
Select `Carrot-WikiExample` as your run configuration and launch!
You are ready to go!

## Result
![Black window that runs your game.](https://i.imgur.com/3QkLELV.png)