# InputManager
InputManager is a class that is instansiated by BaseScene, InputManager manages associations between functions and their corisponding input events. 

## public members
### InputManager
```cpp
InputManager()
```
default constructor, uses no parameters.

***

### listen
```cpp
void listen(
enum inputType type,
int eventID,
std::function<void(lny::Event)>eventFunction)
```
function that causes the InputManager to listen for a specific input, type determines what kind of input is being listened for.

#### parameters
- type          : inputType parameter that determines what kind of input to listen for
- eventID       : sfml event keycode or mouse event to listen for
- eventFunction : callback or lambda function using lny::Event as a parameter

***

### reciveInput
```cpp
void reciveInput(sf::Event myEvent)
```
method used to send an SFML event to the InputManager to be processed
#### parameters
- myEvent : sfml input event to process into an input
