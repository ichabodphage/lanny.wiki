# EntityManager
EntityManager is a factory class that produces and manages entity objects used to interface with the engines component manager. EntityManager is allready instansiated by BaseScene by default.

## public members
### EntityManager
```cpp
EntityManager(ComponentMgr* components)
```
default constructor for EntityManager
#### parameters
- components : pointer back to the engines component manager

***

### entities
```cpp
std::vector<lny::Entity> entities
```
standard vector holding all of the entities created by the EntityManager instance

***

### addEntity
```cpp
lny::Entity addEntity()
```
inserts an entity into entities vector and returns the same entity

***

### deInit
```cpp
void deInit()
```
clears the entities vector and calls deInit on the component manager

***

### sweepInactive
```cpp
void sweepInactive()
```
clears all inactive entities within the EntityManager instance

***

### setMaxEntities
```cpp
void setMaxEntities(size_t newMax)
```
resizes the component table to hold a new amount of entities

#### parameters
- newMax : new component table size

***

### getEntityLimit
```cpp
size_t getEntityLimit()
```
returns the current max amount of entities suported by the component table
