# CompTransform
#### extends [Component](https://github.com/ichabodphage/lanny/wiki/Component)
CompTransform is an entity component that holds the transform of an entity, transform encapsulates entity positon, and is used by the render system to properly position entities
## public members

### CompTransform
```cpp
CompTransform(Vec2 position, float theta = 0.f)
```
default constructor for CompTransform

#### parameters
- position : Vector holding magnitude of the entities position transform
- theta (optional) : float holding current angle of rotation fo the entity
***

### pos
```cpp
Vec2 pos
```
vector holding x and y position of the entity
***

### rotation
```cpp
float rotation = 0.f
```
rotation in degrees of the entity



