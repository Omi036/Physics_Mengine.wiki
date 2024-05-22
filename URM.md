# Uniform Rectilinear Motion
This motion moves on one axis over constant velocity

<img width="400" src="https://i.imgur.com/dhJuqnR.gif">

## Index
1. [Creating a URM](#Creating-a-URM)
2. [Plotting the Motion](#Plotting-the-Motion)
3. [Displaying Info](#Displaying-info)
4. [Reference](#Reference)
   1. [Constructor](#constructor)
   2. [Properties](#properties)
   3. [Methods](#methods)

### Creating a URM
```js
const initialPos = 130 // in meters
const velocity = 30 // in meters/second

const myMRU = new MRU(initialPos , velocity)
```

### Plotting the Motion
Remember that the URM can only be applied to one axis, Y or X.

You can plot the movement on a specific moment
```js
const moment = 5 // in seconds
const yPosition = 100 // in meters
myMRU.plotOverX(yPosition, moment)

const xPosition = 100 // in meters
myMRU.plotOverY(xPosition, moment)
```

You can also plot the movement on real time
```js
const yPosition = 100 
myMRU.plotOverXRealTime(yPosition)

const xPosition = 100 
myMRU.plotOverYRealTime(xPosition)
```

By default, the RealTime uses a scale of 1000, because `millis/1000 = seconds`.  
You can also change the time scale
```js
const scale = 1 // Display on millis, because millis/1 = millis

const yPosition = 100
myMRU.plotOverXRealTime(yPosition, scale )

const xPosition = 100
myMRU.plotOverYRealTime(xPosition, scale )
```

### Displaying Info
Before proceeding, keep in mind you could see information on Spanish.

To plot information, you can use the `.debug()` method:
```js
myMRU.debug()
```
![](https://i.imgur.com/hjVtl6Z.png)  
Additionally, you can change the placement of the debug window applying a Vector2D:
```js
const windowPosition = Vector2.new(20,100)
myMRU.debug(windowPosition)
```
Finally, you can also display realtime data with the `.debugRealTime()` method. It works the same as `.debug()`.
```js
const windowPosition = Vector2.new(20, 75)
myMRU.debugRealTime(windowPosition)
```
![](https://i.imgur.com/vPr3sjf.png)  
### Reference
You want raw info huh? 

#### Constructor
```js
constructor MRU(initialPos: float, velocity: float)
```

#### Properties
```js
MRU.initialPos: float // Initial position 
MRU.velocity: float // Velocity of the Motion 
```

#### Methods
```js
MRU.getPositionAtTime(time: float) -> float  
MRU.getTimeAtPos(pos: float) -> float  
MRU.plotOverX(time: float, y?: float) -> void  
MRU.plotOverY(time: float, x?: float) -> void 
MRU.plotOverXRealTime(y?: float, scale?: float) -> void 
MRU.plotOverYRealTime(x?: float, scale?: float) -> void
MRU.debug(pos?: Vector2) -> void
MRU.debugRealTime(pos?: Vector2) -> void
```
