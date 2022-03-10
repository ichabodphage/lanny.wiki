# CompMovement
#### extends [Component](https://github.com/ichabodphage/lanny/wiki/Component)
CompMovement is a component that is used determine an entities velocity, CompMovement should not be confused with CompTransform, which gives an entity its position.

## public members
### CompMovement
```cpp
CompMovement(Vec2 vel)
```
default constructor for CompMovement

#### parameters
- vel : sf::Vector2f representing velocity

***

### velocity
```
lny::Vec2 velocity
```
velocity vector, has an x and y magnitude values
