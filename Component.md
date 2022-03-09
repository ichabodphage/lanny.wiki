# Component
Component is the base struct for all entity components, its not meant to be instansiated, so it lacks a constructor
all default entity components can be imported all from the header file `engine/Entity/ComponentInclude.hpp`.


## adding new entity components
extra components can be added to the folder via creating a directory in the same directory as the engine folder named `Components` and then creating a file in that folder called `include.hpp`

next, paste `#define EXTRA_COMPONENTS` in `main.cpp` to let the compiler know that you have defined some extra components and to include them from the directory that was just created.

finally put all your entity component headers inside of the Components folder, and then include them in `include.hpp`
to prevent any compiler errors, all entity component headers should contain `#prama once`, however `include.hpp` does not need `pragma once`

## public members

### isActive
```
bool isActive = false
```
boolean value for wheather or not the component is active within the entity.