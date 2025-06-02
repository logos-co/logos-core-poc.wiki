# How to Create a New Module for Logos Core

Note: WIP and subject to change

https://github.com/logos-co/logos-core-poc/issues/82

---

## 1. Create the Module Directory

Navigate to the `modules/` directory and create a new folder for your module:

```sh
cd modules
mkdir my_new_module
cd my_new_module
```

note: The module can be in a separate repo

---

## 2. Create the Interface Header

Create a file named `my_new_module_interface.h`. This defines the API your module exposes.

```cpp
#pragma once

#include "../../core/interface.h"

class MyNewModuleInterface : public PluginInterface
{
public:
    virtual ~MyNewModuleInterface() {}
    Q_INVOKABLE virtual bool foo(const QString &bar) = 0;
};

#define MyNewModuleInterface_iid "org.logos.MyNewModuleInterface"
Q_DECLARE_INTERFACE(MyNewModuleInterface, MyNewModuleInterface_iid)
```

- Change `foo` and `bar` to your desired method and parameter names.
- Update the IID string to match your module.

note: An `#include "interface.h"` is needed for the module, to have an interface the core understands. One can just include this directly in the project. Here it's relative since it's in the same repo and we want take advantage of any changes to the core without having to copy interface files.

---

## 3. Create the Plugin Header

Create `my_new_module_plugin.h`:

```cpp
#pragma once

#include <QtCore/QObject>
#include "my_new_module_interface.h"

class MyNewModulePlugin : public QObject, public MyNewModuleInterface
{
    Q_OBJECT
    Q_PLUGIN_METADATA(IID MyNewModuleInterface_iid FILE "metadata.json")
    Q_INTERFACES(MyNewModuleInterface PluginInterface)

public:
    MyNewModulePlugin();
    ~MyNewModulePlugin();

    Q_INVOKABLE bool foo(const QString &bar) override;
    QString name() const override { return "my_new_module"; }
    QString version() const override { return "1.0.0"; }
};
```

---

## 4. Create the Plugin Implementation

Create `my_new_module_plugin.cpp`:

```cpp
#include "my_new_module_plugin.h"
#include <QDebug>
#include <QCoreApplication>
#include "../../core/plugin_registry.h"

MyNewModulePlugin::MyNewModulePlugin()
{
    qDebug() << "hello world";
}

MyNewModulePlugin::~MyNewModulePlugin() {}

bool MyNewModulePlugin::foo(const QString &bar)
{
    qDebug() << "foo called with:" << bar;
    return true;
}
```

---

## 5. Create the Metadata File

Create `metadata.json`:

```json
{
  "name": "my_new_module",
  "version": "1.0.0",
  "description": "Describe your module here",
  "author": "Your Name or Team",
  "type": "core",
  "category": "custom",
  "main": "my_new_module_plugin",
  "dependencies": [],
  "build": {
    "type": "cmake",
    "files": [
      "my_new_module_plugin.cpp",
      "my_new_module_plugin.h"
    ]
  },
  "capabilities": [
    "custom_capability"
  ]
}
```

---

## 6. Create the CMake Build File

Create `CMakeLists.txt`:

```cmake
set(CMAKE_AUTOMOC ON)

# Plugin sources
set(PLUGIN_SOURCES
    my_new_module_plugin.cpp
    my_new_module_plugin.h
    my_new_module_interface.h
    ${CMAKE_SOURCE_DIR}/../core/interface.h
)

# Create the plugin library
add_library(my_new_module_plugin SHARED ${PLUGIN_SOURCES})

# Set output name without lib prefix
set_target_properties(my_new_module_plugin PROPERTIES
    PREFIX "")

# Link Qt libraries
target_link_libraries(my_new_module_plugin PRIVATE Qt${QT_VERSION_MAJOR}::Core)

# Include directories
target_include_directories(my_new_module_plugin PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/../core
)

# Set common properties for both platforms
set_target_properties(my_new_module_plugin PROPERTIES
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/modules"
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/modules"
    BUILD_WITH_INSTALL_RPATH TRUE
    SKIP_BUILD_RPATH FALSE)

if(APPLE)
    set_target_properties(my_new_module_plugin PROPERTIES
        INSTALL_RPATH "@loader_path"
        INSTALL_NAME_DIR "@rpath"
        BUILD_WITH_INSTALL_NAME_DIR TRUE)
    add_custom_command(TARGET my_new_module_plugin POST_BUILD
        COMMAND install_name_tool -id "@rpath/my_new_module_plugin.dylib" $<TARGET_FILE:my_new_module_plugin>
        COMMENT "Updating library paths for macOS"
    )
else()
    set_target_properties(my_new_module_plugin PROPERTIES
        INSTALL_RPATH "$ORIGIN"
        INSTALL_RPATH_USE_LINK_PATH FALSE)
endif()
```

---

## 7. Register the Module in the Build System

Edit `modules/CMakeLists.txt` and add:

```cmake
add_subdirectory(my_new_module)
```

---

## 8. Build the Project

From the root of your project:

```sh
./scripts/clean.sh && ./scripts/run_app.sh all
```

---

## 9. Test Your Module

- Start the Logos Core app.
- Your module should be detected and loaded.
- Check the logs for `"hello world"` and `"foo called with:"` messages when you invoke the API.

---

## 10. Customize

- Add more methods to your interface and implementation as needed.
- Update metadata and capabilities to reflect your module’s features.

---

## Reference

See `modules/template_module` for a working example.
