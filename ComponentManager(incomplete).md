# ComponentManager 
ComponentManager is a template class that manages a component table for entities within the engine. internally ComponentManager Manages components in such a way to make it easier for processor to opperate on many components of the same type all at once. ComponentManager type Declarations use multiple types, which are the types of the entity components that will be managed.

the engine by default uses the template deffinition `DEFAULT_MANAGER` defined in the header file of ComponentManager.
```cpp
#define DEFAULT_MANAGER ComponentManager<lny::CompShape, lny::CompTransform,lny::CompBB,lny::CompMovement>
```
if more components are needed, TypeDefs.hpp (the file that determines the type of ComponentManager to use) allows an alternative deffinition of the component manager as `COMPONENT_MANAGER`

## public members