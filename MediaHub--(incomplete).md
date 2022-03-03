# MediaHub
MediaHub is a template class used to hold children of BaseMediaManager, all Default media managers are instansiated under the type `GLOBAL_MEDIA`
## public members
### MediaHub
```cpp
MediaHub(std::string pathOne)
```
default constructor using base asset path
#### parameters
- pathOne : path from the root directory of main to the asset folder
***
### get
```cpp
template <class managerType> managerType& get()
```
template function that returns a media manager with the type managerType
***
### setFolder
#### parameters
 
