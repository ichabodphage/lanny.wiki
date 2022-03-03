# BaseMediaManager
template class used as a parent class for all the engines media managers

## protected members
### assets
```cpp
std::map<std::string, type> assets
```
ordered map containing string asset type pairs
***

### assetFolder
```cpp
std::string assetFolder
```
subdirectory of the main assets folder the media manager reads from

## public members

### BaseMediaManager
```cpp
BaseMediaManager()
```
default constructor of the base media manager, sets the default assetsFolder to an empty string