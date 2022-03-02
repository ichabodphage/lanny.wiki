# BaseScene
BaseScene is a class used as a parent class for scene classes used to designate different sections of a game/app that encapsulate differnt behaviors.
scenes are essential for defining behavior within the engine.

## protected members

### window
```
std::shared_ptr<sf::RenderWindow> window
```
pointer back to the engines window

***

### entityManager
```
lny::EntityManager
```
scenes entity manager

***

### globalEngine
```
lny::LannyEngine* globalEngine
```
pointer back to the engine

***

### globalMedia
```
lny::GLOBAL_MEDIA globalMedia
```
pointer back to engines media manager

***

### localRenderer
```
lny::RenderSystem localRenderer
```
render system instance used as a default renderer

***

## public members