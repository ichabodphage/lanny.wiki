# Entity
Entity is a class that acts as an interface inbetween the ComponentManager and scenes. instances of Entity are created by EntityManager, and should not be instansiated ouside of the EntityManager

## public members

### Entity
```cpp
Entity(size_t index, ComponentMgr* componentManager)
```
Default constructor for Entity.
#### parameters
- index : index of the entity in the component table
- componentManager : component manager for the entities components

***

### getComponent
```cpp
template<typename T> T& getComponent()
```
method that gets an entities component with type T from the entities component manager

***

### hasComponent
```cpp
template<typename T> bool hasComponent()
```
returns a boolean value for wheather or not the enity has a specific component of Type T

***

### isActive
```cpp
bool isActive()
```
returns a boolean value for wheather or not the entity is active

***

### destroy
```cpp
void destroy()
```
marks the entity for deletion in the next frame

### getid
```cpp
size_t getid()
```
returns the id of the entity
