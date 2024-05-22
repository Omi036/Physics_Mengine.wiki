# Uniformly Accelerated Rectilinear Motion
As the URM, this motion only happens over one axis, but with changes in the velocity.  
UARM is mostly the same as URM but with a few changes in the constructor.  
<img width="600" src="https://i.imgur.com/XCIZ9NB.gif">

## Index
1. [Creating a UARM](#Creating-a-UARM)
2. [Plotting the Motion](#Plotting-the-Motion)
3. [Displaying Info](#Displaying-info)
4. [Reference](#Reference)
   1. [Constructor](#constructor)
   2. [Properties](#properties)
   3. [Methods](#methods)

## Creating a UARM
```js
const initialPos = 130 // in meters
const initialVelocity = 5 // in meters/second
const acceleration = 20 in meters^2/second

const myMRUA = new MRUA(initialPos, initialVelocity, acceleration)
```

## Plotting the Motion
Remember that the UARM can only be applied to one axis, Y or X.

You can plot the movement on a specific moment:
```js
const moment = 5 // in seconds
const yPosition = 100 // in meters
myMRUA.plotOverX(yPosition, moment)

const xPosition = 100 // in meters
myMRUA.plotOverY(xPosition, moment)
```
You can also plot the movement on real time
```js
const yPosition = 100 
myMRUA.plotOverXRealTime(yPosition)

const xPosition = 100 
myMRUA.plotOverYRealTime(xPosition)
```
By default, the RealTime uses a scale of 1000, because `millis/1000 = seconds`.  
You can also change the time scale
```js
const scale = 1 // Display on millis, because millis/1 = millis

const yPosition = 100
myMRUA.plotOverXRealTime(yPosition, scale )

const xPosition = 100
myMRUA.plotOverYRealTime(xPosition, scale )
```

## Displaying Info
Before proceeding, keep in mind you could see information on Spanish.

To plot information, you can use the `.debug()` method:
```js
myMRUA.debug()
```
![](https://i.imgur.com/g0qMayW.png)  
Additionally, you can change the placement of the debug window applying a Vector2D:
```js
const windowPosition = Vector2.new(20,100)
myMRUA.debug(windowPosition)
```
Finally, you can also display realtime data with the `.debugRealTime()` method. It works the same as `.debug()`.
```js
const windowPosition = Vector2.new(20, 75)
myMRUA.debugRealTime(windowPosition)
```
![](https://i.imgur.com/RZtWTtT.png)  
## Reference
### Constructor
```js
constructor MRUA(initialPos: float, initialVelocity: float, acceleration: float)
```

### Properties
```js
MRUA.initialPos: float // Initial position 
MRUA.initialVelocity: float // Velocity of the Motion 
MRUA.acceleration: float // Acceleration of the Motion
```

### Methods
```js
MRUA.getPositionAtTime(time: float) -> float  
MRUA.getVelocityAtTime(pos: float) -> float  
MRUA.getTimeAtVelocity(velocity: float) -> float
MRUA.plotOverX(time: float, y?: float) -> void  
MRUA.plotOverY(time: float, x?: float) -> void 
MRUA.plotOverXRealTime(y?: float, scale?: float) -> void 
MRUA.plotOverYRealTime(x?: float, scale?: float) -> void
MRUA.debug(pos?: Vector2) -> void
MRUA.debugRealTime(pos?: Vector2) -> void
```
