# RenderBatch
RenderBatch is a class that is used to manage batch rendering of RenderRect objects, mostly to aid preformance by reducing draw calls

## public members

### RenderBatch
```cpp
RenderBatch(
size_t maxBatchSize)
```
RenderBatch default constructor

#### parameters
- maxBatchSize : max size of the render batch


```cpp
RenderBatch(
size_t maxBatchSize,
sf::Texture* texture)
```
RenderBatch constructor with both batch size and a draw texture

#### parameters
- maxBatchSize : max size of the render batch
- texture      : texture vertecies within the batch will be rendered with

***

### addVerticies
```cpp
void addVerticies(lny::RenderRect rectToInsert)
```
adds the verticies of a RenderRect to the batch

#### parameters
- rectToInsert : RenderRect to insert into the batch

***

### clear
```cpp
void clear()
```
clears the RenderBatch of its verticies

***

### size
```cpp
size_t size()
```
returns the current amount of items within the batch

*** 

### getVerticies

```
std::vector<sf::Vertex>& getVerticies()
```
returns the verticies within the renderBatch

***

### draw
```cpp
virtual void draw(sf::RenderTarget& target, sf::RenderStates states)const
```
draw function of the RenderBatch, draws the entire batch to an sf::RenderTarget

#### parameters
- target : sf::RenderTarget to draw too
- states : sfml renderstates of the batch