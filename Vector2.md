# Vector2D
Vectors2 are two-dimensional matrices used to represent coordinates.

## Creating a Vector2
```js
const x = 100
const y = 140

const position = new Vector2(x, y)
// Or...
const position2 = Vector2.new(x, y)
```

## Deconstructuring
We can get both axis's by using `.x` or `.y`
```js
const horizontal = myVector2.x
const vertical = myVector2.y
```
Or we can destructure it using `.toArray()`
```
const normalArray = myVector2.toaArray() // [100, 140]
```
## Reference
### Constructor
```js
constructor Vector2(x: float, y:float)
```
### Properties
```js
Vector2.x: float
Vector2.y: float
Vector2.module: float
```
### Methods
```js
(Static) Vector2.new(x: float, y:float) -> Vector2
Vector2.toArray() -> Array<int>
Vector2.sum(otherVector: Vector2) -> Vector2 // Summation of two vectors
Vector2.diff(otherVector: Vector2) -> Vector2 // Difference of two vectors
```