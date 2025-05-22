# **Rhy Engine**
Overview
Rhy Engine is a modular, C++17 game/application engine designed for flexibility and extensibility. It features a modern event system, layer-based architecture, and integrates popular libraries such as GLFW, Glad, and ImGui for windowing, OpenGL context, and immediate-mode GUI support.
***

### **Features**
* Cross-platform (Windows focused for now)
* Layer System: Modular logic separation via layers and overlays
* Event System: Type-safe, category-based event dispatching
* ImGui Integration: Built-in support for Dear ImGui
* OpenGL Rendering: Managed via Glad and GLFW
* DLL-based Engine: Engine is built as a shared library for easy integration and hot-reloading
* Custom Logging and Assertion Macros
* Premake Build System: Easy project configuration and dependency management

***

### **Prerequisites**
* Visual Studio 2022 (or compatible C++17 compiler)
* Premake5
* Git (with submodule support)

Cloning the Repository
```
git clone --recurse-submodules https://github.com/xTriplex/Rhy.git 
cd rhy-engine
```


***

### **Building**
Run the **_GenerateProjectFiles.bat_** file.


***

### **Project Structure**
```
Rhy/                  # Engine source code
  src/Rhy/            # Core engine modules
  src/Platform/       # Platform-specific code (e.g., Windows)
  vendor/             # Third-party libraries (GLFW, Glad, ImGui, spdlog)
Sandbox/              # Example application using the engine
premake5.lua          # Build configuration
```


***

## **Key Concepts**
### **Layer System**
* Layer:
Base class for modular logic (game, UI, editor, etc.).
Override OnAttach, OnDetach, OnUpdate, and OnEvent for custom behavior.
* LayerStack:
Manages the order and lifetime of layers and overlays.

### **Event System**
* Event:
Base class for all events (window, input, etc.), with type and category information.
* EventDispatcher:
Type-safe event routing to appropriate handlers.

### **ImGui Integration**
* ImGuiLayer:
Handles ImGui context setup, frame lifecycle, and rendering.

***
### **Example Usage**
```
class ExampleLayer : public Rhy::Layer
{
public:
    ExampleLayer() : Layer("Example") {}

    void OnUpdate() override
    {
        R_INFO("ExampleLayer::Update");
    }

    void OnEvent(Rhy::Event& event) override
    {
        R_TRACE("{0}", event);
    }
};

class Sandbox : public Rhy::Application
{
public:
    Sandbox()
    {
        PushLayer(new ExampleLayer());
    }
};

Rhy::Application* Rhy::CreateApplication()
{
    return new Sandbox();
}
```