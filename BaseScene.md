# BaseScene
BaseScene is a class used as a parent class for scene classes used to designate different sections of a game/app that encapsulate differnt behaviors.
scenes are essential for defining behavior within the engine.

## protected members

### window
```cpp
std::shared_ptr<sf::RenderWindow> window
```
pointer back to the engines window

***

### entityManager
```cpp
lny::EntityManager
```
scenes entity manager

***

### globalEngine
```cpp
lny::LannyEngine* globalEngine
```
pointer back to the engine

***

### globalMedia
```cpp
lny::GLOBAL_MEDIA globalMedia
```
pointer back to engines media manager

***

### localRenderer
```cpp
lny::RenderSystem localRenderer
```
render system instance used as a default renderer

***

## public members

### BaseScene
```cpp
BaseScene(
std::shared_ptr<sf::RenderWindow> localWindow,
lny::LannyEngine* engine,
lny::GLOBAL_MEDIA* media,
ComponentMgr* components) 
```
default constructor for scene

#### parameters
- localWindow  : pointer back to the engines RenderWindow
- engine       : pointer back to the engine
- media        : pointer to the engines media manager
- components   : pointer to the engines component manager

***

### kill
```cpp
void kill()
```
stops all processes in the scene, automatically called by the engine on the current scene when a new scene is loaded

***

### init()
```cpp
virtual void init()
```
function that initalizes all of the scenes inputs and entities, gets called by the engine when a scene is loaded


***

### run

```cpp
virtual void run(float delta)
```
function that updates every frame, processes scene event loops that are dependant on how long it took for non frame independant processes to run

#### parameters
- delta : amount of time it took for non frame dependant processes to tun

***

### run_frameIndependant
```cpp
virtual void run_frameIndependant()
```
function that runs before the run function, runs process that do not rely on knowing the current framerate
