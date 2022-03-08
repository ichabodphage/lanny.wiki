# lanny engine documentation
here you can find the documentation for the classes and functions that lanny implements

every class or function within the engine uses namespace `lny`

(items without links do not have documentation yet)
## classes

### general engine classes
- [LannyEngine](https://github.com/ichabodphage/lanny/wiki/LannyEngine)
- [BaseScene](https://github.com/ichabodphage/lanny/wiki/BaseScene)

### rendering classes
- [RenderSystem](https://github.com/ichabodphage/lanny/wiki/RenderSystem)
- [RenderBatch](https://github.com/ichabodphage/lanny/wiki/RenderBatch)
- [RenderRect](https://github.com/ichabodphage/lanny/wiki/RenderRect)
- [Texture](https://github.com/ichabodphage/lanny/wiki/Texture)

### media management classes
- [MediaHub](https://github.com/ichabodphage/lanny/wiki/MediaHub)
- [BaseMediaManager](https://github.com/ichabodphage/lanny/wiki/BaseMediaManager)
  - [TextureManager](https://github.com/ichabodphage/lanny/wiki/TextureManager)
  - [MusicManager](https://github.com/ichabodphage/lanny/wiki/MusicManager)

### input management classes
- [Event](https://github.com/ichabodphage/lanny/wiki/Event)
- [InputHandler](https://github.com/ichabodphage/lanny/wiki/InputHandler)
- [InputManager](https://github.com/ichabodphage/lanny/wiki/InputManager)
#### enumerators
- [inputType](https://github.com/ichabodphage/lanny/wiki/enum-inputType)

### Entity classes
- [Entity](https://github.com/ichabodphage/lanny/wiki/Entity)
- [ComponentManager](https://github.com/ichabodphage/lanny/wiki/ComponentManager)
- EntityManager

### entity component classes
- Component
- CompBB
- CompMovement
- CompShape
- CompTransform

### helper classes
- MemoryPool

# todo
these are features that still need to be implemented into the engine

- [ ] implement method of allowing scenes to use different components from one another and transfer component management to scenes from the engine
- [ ] implement a render system that is more in line with standard ECS architecture
- [ ] implement texture atlassing/spritesheet support
