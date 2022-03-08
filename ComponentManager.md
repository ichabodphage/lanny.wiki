# ComponentManager 
ComponentManager is a template class that manages a component table for entities within the engine. internally ComponentManager Manages components in such a way to make it easier for processor to opperate on many components of the same type all at once. ComponentManager type Declarations use multiple types, which are the types of the entity components that will be managed.

the engine by default uses the template deffinition `DEFAULT_MANAGER` defined in the header file of ComponentManager.
```cpp
#define DEFAULT_MANAGER ComponentManager<lny::CompShape, lny::CompTransform,lny::CompBB,lny::CompMovement>
```
if more components are needed, TypeDefs.hpp (the file that determines the type of ComponentManager to use) allows an alternative deffinition of the component manager as `COMPONENT_MANAGER`8

## public members
### ComponentManager
```cpp
ComponentManager(size_t maxEntities)
```
default constructor of ComponentManager.

#### parameters
- maxEntities : amount of entities supported by ComponentManager

***
### addEntity
```cpp
size_t addEntity()
```
reserves a column in the component table for an entity and returns the index of the column

***
###
```cpp
void destroyEntity(size_t index)
```
destroys an entity along with its components

#### parameters
- index : id of the entity to destroy

***
### getComponent
```cpp
template<typename T> T& getComponent(size_t entityIndex)
```
returns the adress of a specific component of an entity with type T
#### parameters
- entityIndex : id of the entity to fetch the component from

***
### deInit
```cpp
void deInit()
```
frees all columns in the component table for new entities, does not deallocate the memory reserved for the component table

***
### deactivate
```cpp
void deactivate()
```
frees all the memory held by the component table
***
### setMaxEntityCount
```cpp
void setMaxEntityCount(size_t newMax)
```
resizes the component table
#### parameters
- newMax : new max size of each row of the component table

***

### getEntityLimit
```cpp
size_t getEntityLimit()
```
returns the max amount of entities supported by the component manager
