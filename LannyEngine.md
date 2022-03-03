LannyEngine is a class with the purpose of managing and loading scenes, along with holding classes that are essential for scenes to function (like asset managemet classes and component management classes.

## public members

### LannyEngine

```cpp
LannyEngine(
sf::VideoMode video,
std::string name,
std::string assetPath,
size_t maxEntities = 3000)
```
default constructor

#### parameters
- video       : sf::VideoMode holding the size and video options for the render window
- name        : name of the window
- assetPath   : path to the folder holding all assets for the engine to load assets from
- maxEntities : max amount of entities allowed by the engines component manager

***

### loadScene

```cpp
template<typename SceneType> void loadScene(std::string sceneName)
```

template method that loads a scene into the engine with SceneType.

#### parameters
- SceneType : scene class that extends BaseScene to load into the engine
- sceneName : name of scene within the engine


***
### playScene

```cpp
void playScene(std::string sceneName)
```

method that causes the engine to begin playing a scene with the name sceneName

#### parameters
- sceneName : name of the scene to run
