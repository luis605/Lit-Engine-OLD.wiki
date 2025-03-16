# Overview of the core components
Lit Engine is built with ease of use and performance in mind, combining **raylib** for rendering, **Dear ImGui** for UI, and **Python & C++** for scripting.

Lit Engine contains **2 main directories**:
 - [`Include`](https://github.com/luis605/Lit-Engine/tree/main/include): Stores the source code for all project dependencies required for building the engine.
 - [`Engine`](https://github.com/luis605/Lit-Engine/tree/main/Engine): Houses the engine's source code, organized into multiple sub-directories for various functionalities.

All of the engine’s features are written in C++. The engine’s source code is structured into different modules, each handling a specific task but working together to form the complete Lit Engine. The [`Engine`](https://github.com/luis605/Lit-Engine/tree/main/Engine) folder has **7 modules**:
 - [`Core`](https://github.com/luis605/Lit-Engine/tree/main/Engine/Core): Contains the foundational components for engine initialization, event handling, global variables, and core utilities
 - [`Editor`](https://github.com/luis605/Lit-Engine/tree/main/Engine/Editor): Houses the tools needed to manage scenes, assets, and experiences, such as the **Inspector**, **Assets Explorer**, and **Code Editor**.
 - [`GUI`](https://github.com/luis605/Lit-Engine/tree/main/Engine/GUI): Manages in-game User Interface (UI) such as **Buttons**, **Text**, **Tooltips** and **Videos**.
 - [`Lighting`](https://github.com/luis605/Lit-Engine/tree/main/Engine/Lighting): A directory containing GLSL shaders and C++ code responsible for managing the GPU's operations.
 - [`Physics`](https://github.com/luis605/Lit-Engine/tree/main/Engine/Physics): Implements the Physics Manager, which manages the physics world and its objects.
 - [`Plugins`](https://github.com/luis605/Lit-Engine/tree/main/Engine/Plugins): Contains the Plugin Manager, which handles loading, executing, and finalizing plugins during the program's lifecycle.
 - [`Scripting`](https://github.com/luis605/Lit-Engine/tree/main/Engine/Scripting): Manages runtime Python execution using Pybind11, bridging Python and C++ for seamless integration.