# Texture
Texture is a struct meant to manage textures loaded into the engine, the struct is designed to support both individual textures and textures pulled from a texture atlas.
## public members

### Texture
```cpp
Texture();
```
default constructor for Texture, represents an empty Texture 

```cpp
Texture(std::shared_ptr<sf::Texture> text);
```
constructor for Texture holding singular texture
#### parameters
- text : shared pointer to sf::Texture 

```cpp
Texture(
std::shared_ptr<sf::Texture> text, 
lny::Vec2u pos,
lny::Vec2u texSize);
```
constructor for Texture inside of a Texture atlas or spritesheet
#### parameters
- text    : pointer to the sf::Texture with all of the atlas/spritesheet textures
- pos     : position of the texture on the atlas/spritesheet
- texSize : size of the subTexture
***

### textureImage
```cpp
std::shared_ptr<sf::Texture> textureImage;
```
pointer to the raw sf::Texture in memory
***

### offset
```cpp
lny::Vec2u offset;
```
offset of the texture on the sf::Texture, used mostly on sf::Textures that hold multiple textures like on texture atlasses or spriteSheets
***

### size
```cpp
lny::Vec2u size;
```
size of the texture, used as the size of the sf::Texture when representing one texture, otherwise set to the size of the region containing the texture inside of the sf::Texture
***