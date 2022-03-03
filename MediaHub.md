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
```cpp
template <class managerType> void setFolder(std::string path)
```
method that sets the subfolder inside of the assets folder to load assets from
#### parameters
- path : file path from the assets folder
