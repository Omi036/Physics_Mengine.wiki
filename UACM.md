# Uniformly Accelerated Circular Motion
In this motion, the body runs over a circle trayectory changing the velocity.  
It is mostly the same as the UCM.  
<img width="400" src="https://i.imgur.com/bSC7LQK.gif">  

## Index
1. [Creating a UACM](#Creating-a-UACM)
2. [Plotting the Motion](#Plotting-the-Motion)
3. [Displaying Info](#Displaying-info)
4. [Reference](#Reference)
   1. [Constructor](#constructor)
   2. [Properties](#properties)
   3. [Methods](#methods)

## Creating a UACM
```js
const center = Vector2.new(200,200) // in meters
const initialAngle = 0 // in radians
const initialAngularVelocity = 4 // in rad/s
const angularAcceleration = 15 // in rad^2/s
const radius = 100 // in meters

const myMCUA = new MCUA(center, initialAngle, initialAngularVelocity, angularAcceleration, radius)
```
## Plotting the Motion
We can plot the motion at a specific moment by using the `.plot()` method.
```js
const moment = 3 // in seconds
myMCUA.plot(moment)
```
![](https://i.imgur.com/PAv072l.png)  
We can also plot the motion in real time by using the `.plotRealtime()` method
```js
myMCUA.plotRealTime()
```

## Displaying Info
We can retrieve information by using `.debug()`
```js
myMCUA.debug()
```
![](https://i.imgur.com/XrsZQSv.png)  
We can also move the information window by passing a Vector2 as a parameter.
```
const placement = Vector2.new(200,100)
myMCUA.debug(placement)
```
To get real time information, we use the `.debugRealTime()` method.
```js
myMCUA.debugRealTime()
```
![](https://i.imgur.com/79yWwNg.png)  
## Reference
### Constructor
```js
constrcutor MCUA(center: Vector2, initialAngle: float, initialAngularVelocity: float, angularAcceleration: float, radius: float)
```
### Properties
```js
MCUA.center: Vector2 // Center of the circle
MCUA.angularAcceleration: float // Angular Acceleration of the motion
MCUA.initialAngle: float // Starting angle (in radians)
MCUA.initialAngularVelocity: float // Starting Angular Velocity
MCUA.initialCentrAcceleration: float // Starting centripetal acceleration
MCUA.initialLinearVelocity: float // Starting linear velocity
MCUA.radius: float // Radius width (in meters)
```

### Methods
```js
MCUA.getAngleAtTime(time: float) -> float
MCUA.getAngularVelocityAtTime(time: float) -> float
MCUA.getPositionAtTime(time: float) -> Vector2
MCUA.plot(time: float) -> void
MCUA.plotRealTime(scale?: float) -> void
MCUA.debug(pos?: Vector2) -> void
MCUA.debugRealTime(pos?: Vector2, scale?: float) -> void
```