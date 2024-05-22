# Uniform Circular Motion
This movements is bidimensional, following a round trayectory but with constant velocity.  
![](https://i.imgur.com/eDxkYbM.gif)

## Index
1. [Creating a UCM](#Creating-a-UCM)
2. [Plotting the Motion](#Plotting-the-Motion)
3. [Displaying Info](#Displaying-info)
4. [Reference](#Reference)
   1. [Constructor](#constructor)
   2. [Properties](#properties)
   3. [Methods](#methods)

## Creating a UCM
```js
const center = Vector2.new(200,200) // in meters
const initialAngle = 0 // in rads
const angularVelocity = 10 // in rad/s
const radius = 100 // in meters

const myMCU = new MCU(center, initialAngle, angularVelocity, radius)
```

## Plotting the Motion
It is easier to plot a UCM than a URM nor UARM.  
You can plot a specific moment by using the `.plot(moment)` method
```js
const moment = 4 // in seconds
myMCU.plot(moment)
```
![](https://i.imgur.com/6Z1jQ5f.png)  
Or you can plot it in real time by using the `.plotRealTime()` method with a time scale.
```js
const scale = 1000 // because millis/1000 = seconds
myMCU.plotRealTime(scale)
```
![](https://i.imgur.com/eDxkYbM.gif)  
## Displaying Info
Before proceeding, keep in mind you could see information on Spanish.

To plot information, you can use the `.debug()` method:
```js
myMCU.debug()
```
![](https://i.imgur.com/2lD3y8w.png)  
Additionally, you can change the placement of the debug window applying a Vector2D:
```js
const windowPosition = Vector2.new(20,100)
myMCU.debug(windowPosition)
```
Finally, you can also display realtime data with the `.debugRealTime()` method. It works the same as `.debug()`.
```js
const windowPosition = Vector2.new(20, 75)
myMCU.debugRealTime(windowPosition)
```
![](https://i.imgur.com/mvPnqCX.png)  
## Reference

### Constructor
```js
constructor MCU(center: Vector2, initialAngle: float, angularVelocity: float, radius: float)
```

### Properties
```js
MCU.center: Vector2 // Position of the center
MCU.radius: float // Radius of the circle
MCU.angularVelocity: float // Angular velocity of the motion
MCU.initialAngle: float // Angle at the start (in radians)
MCU.linearVelocity: float // Linear velocity of the motion
MCU.normalAcceleration: float // Normal acceleration of the motion
MCU.frequency: float // Number of spins that completes in one second
MCU.period: float // Inverted time of frequency
```

### Methods
```js
MCU.getPositionAtTime(time: float) -> Vector2  
MCU.getSpaceAtTime(time: float) -> float  
MCU.getAngleAtTime(time: float) -> float
MCU.plot(time: float) -> void 
MCU.plotRealTime(scale?: float) -> void 
MCU.debug(pos?: Vector2) -> void
MCU.debugRealTime(pos?: Vector2) -> void
```
