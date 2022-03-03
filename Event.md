# Event
Event is a struct that holds basic input event parameters, used in InputHandlers as their function parameters

## public members

### Event
```cpp
Event(bool on,lny::Vec2 mag)
```
default constructor for Event struct
#### parameters
- on  : bool for if the event has been started or stoped
- mag : magnitude of the event

### active
```cpp
bool active
```
boolean value for wheather or not the event started or stoped

***
### magnitude
```
lny::Vec2 magnitude
```
magnitude of the event, used in mouse events