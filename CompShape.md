# CompShape
#### extends [Component](https://github.com/ichabodphage/lanny/wiki/Component)
CompShape is a component that holds an `lny::RenderRect`, the component is primarily used to define a renderable set of verticies used on a specific entity
## public members
### CompShape
```cpp
CompShape(Vec2 size)
```
default constructor, uses one parameter

#### parameters
- size : vector representing magnitide of the width and height of the shape

```cpp
CompShape(Vec2 size,lny::Texture* tex)
```
constructor using both size and texture parameters
#### parameters
- size : vector representing magnitide of the width and height of the shape
- tex : pointer to texture from the texture manager

***

### shape
```cpp
lny::RenderRect shape
```
RenderRect holding all of the components data
