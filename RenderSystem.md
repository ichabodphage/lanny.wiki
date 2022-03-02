# RenderSystem
RenderSystem is a class that manages the rendering of entities with rendershape components, internally the class renders entities by batching them together as vertex arrays bassed upon their texture and renders each entity with a specific texture all at once.

## public members

### RenderSystem
```cpp
RenderSystem(
std::shared_ptr<sf::RenderWindow> window,
lny::EntityManager * manager,
size_t max)
```
default constructer of the render system, called in the constructor of BaseScene.

#### parameters
- window  : pointer back to engines render window
- manager : pointer back to scenes entity manager
- max     : max allowed batch size, automatically initated as max entity count
***

### render
```cpp
void render()
```
method that renders all renderable entities found in the component manager

***

### batchSize
```cpp
size_t batchSize()
```

method that returns the current max allowed batch size