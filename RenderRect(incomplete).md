# RenderRect
RenderRect is a class that holds a renderable entity used by RenderBatch to hold and compute positions of renderable verticies
## public members

### RenderRect
```cpp
RenderRect(lny::Vec2 nsize);
```
default constructor with size of the RenderRect
#### parameters
- nsize : width/height of the RenderRect

```cpp
RenderRect(lny::Vec2 nsize, 
lny::Texture* newTexture);
```
RenderRect constructor with both size and texture
#### parameters
- nsize      : width/height of the RenderRect
- newTexture : texture of the RenderRect
***

### setPos
```cpp
void setPos(lny::Vec2 pos);
```
changes the position of the RenderRect
#### parameters
- pos : new position of the RenderRect
***
### getPoints
```cpp
sf::Vertex* getPoints();
```
returns a pointer to the vertex array holding all of the points of the RenderRect
### setFillColor
```cpp
void setFillColor(sf::Color newColor);
```
sets the tint of the RenderRect
#### parameters
- newColor : color that the RenderRect will be tinted to
***

### setTexture
```cpp
void setTexture(lny::Texture * newTexture);
```
sets the texture of the RenderRect
#### parameters
- newTexture : new texture to apply to the renderRect
***

### getTexture
```
sf::Texture * getTexture();
```
returns the internal sf::Texture used by the RenderRect