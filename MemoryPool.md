# MemoryPool
MemoryPool is a helper template class that manages a fixed size memory pool with constant insertion and deletion times.

Memory pool works by using a linked list where each list item holds a pointer to the last free index allocaed within the memory pool. for this reason items must be placed within the last free index allocated within the pool. free indexes automatically get reset to a defalt value when deallocated

## public members
### MemoryPool
```cpp
MemoryPool(size_t maxSize, T defaultVal)
```
default constructor for MemoryPool

#### parameters
- maxSize : size of the memory pool
- defaultVal : value all free indexes get assigned as

***

### size
```cpp
size_t size()
```
returns the current max size of the memory pool

***

### allocate
```cpp
size_t allocate(T value)
```

allocates a value within the memory pool and returns its index

***

### deallocate
```cpp
void deallocate(size_t index)
```
frees a value at a specific index for new items

***

### getValue
```cpp
T getValue(size_t index)
```
returns the value of an item at a specific index

#### parameters
- index : index inside the pool to access
