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
