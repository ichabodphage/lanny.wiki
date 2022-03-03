# InputHandler
InputHandler is a tiny wraper class that holds a function that gets called when InputManager recives an input with an event type currently being listened for
## public members
### eventFunction
```cpp
std::function<void(lny::Event)> eventFunction;
```
function that uses an event as a parameter, often initalized as a lambda
