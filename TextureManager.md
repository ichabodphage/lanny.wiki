# TextureManager
#### extends [BaseMediaManager](https://github.com/ichabodphage/lanny/wiki/BaseMediaManager)
TextureManager is a class that handles loading of textures within the engine, it can be accessed from the MediaHub via its get template function
```cpp
globalMedia->get<lny::TextureManager>()
```
## public memebers

### TextureManager
```cpp
TextureManager()
```
default constructor for TextureManager, creates a TextureManager that pulls assets from the parent asssets file.

***

### loadTexture
```cpp
void loadTexture(std::string name,std::string path)
```
loads a texture initalized in the map with name as its key and the file as path inside of the TextureManagers asset folder

#### parameters
- name : name of the texture in the TextureManager
- path : file path of the TextureManager from its asset folder

***

### unloadTexture
```cpp
void unloadTexture(std::string name)
```
removes a texture with name from the TextureManager
#### parameters
- name : name of the texture to unload

***

### dumpTextures
```cpp
void dumpTextures()
```
removes all of the textures currently in the texture manager

***

### getTexture
```cpp
lny::Texture* getTexture(std::string texName)
```
returns a pointer to the texture in the map named texName
#### parameters
- texName : name of the texture to retreive from the map
