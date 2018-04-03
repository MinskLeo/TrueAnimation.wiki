# Welcome!
Welcome to the TrueAnimation WIKI! Here you can see an extended documentation version of this lib.
# Methods Syntax
This block will consider the syntax of the library methods, description of this methods, their behavior, as well as each of the obtained parameters.

## **constructor(element, animations,options)**
1. ### Description
In this function main variables (fields) of the class binds with values that gives as arguments. Also here is some calculations that is really necessary.


**Why not to make all calculations in `init()` or `start()` methods?**

_Because in some cases calculations can take a lot of time (maybe a second or two), so animation won't start in one moment. This would lead to a unexpected delay and the desired effect will be late._

2. ### Syntax
```
let variable_name = new TrueAnimation( [HTMLElement] element, [Array] animations, [Array] options );
```
3. ### Parameters
**element** - This is main HTMLElement to which animations will be applied

```
let a = document.querySelector('.square');
... = new TrueAnimation(a, ..., ...);
```
**animations** - This is an Array of String objects that contains the names of the parameters that should be changed
```
let b = ["height", "width", "opacity"];
... = new TrueAnimation(..., b, ...);

```
**options** - This is an Array of Associative arrays that contains some properties, such as:

- duration - number that contains duration of that transition in milliseconds
- timingFunction 
- lastValue - The value to which you want to bring the corresponding parameter


```
let c = [{
    duration: 500,
    timingFunction: "linear",
    lastValue: "20px"
  },{
    duration: 210,
    timingFunction: "ease",
    lastValue: "0"
  },{
    duration: 300,
    timingFunction: "ease-in",
    lastValue: "5rem"
  }];
... = new TrueAnimation(..., ..., c);
```
## General example
In most cases it should look like that
```
let variable_name = new TrueAnimation(document.querySelector('.square'), ["height", "width", "opacity"], [{
    duration: 500,
    timingFunction: "linear",
    lastValue: "20px"
  },{
    duration: 210,
    timingFunction: "ease",
    lastValue: "0"
  },{
    duration: 300,
    timingFunction: "ease-in",
    lastValue: "5rem"
  }]);
```
## **init()**
1. ### Description
This method generally needs for binding CSS transition property. Method takes result of calculations that happend in constructor(element,animations,options) method. 

`init()` also saves your current transition property values.

2. ### Syntax
Just use this method without any params.
```
let anim = new TrueAnimation(...,...,...);
anim.init();
```
3. ### Parameters
For now, there is no parameters that this method handles.

## **start(undo)**
1. ### Description
This method starts an animation. At the end it cleans element transition property and restores your backuped value.

2. ### Syntax

Before using this method you must use `init()` that will bind transition property.
```
let anim = new TrueAnimation(...,...,...);

anim.init(); //It's necessary before using start() method

anim.start(); //Then just call it and animation will be played
```

3. ### Parameters
For now this method receives only one argument 'undo'. It can be String or Boolean - no matter. if it's not null and not undefined - `start()` method will work with reversed arrays of animation.

## `Important!`
If you need to play the animation again (use `start()` or `undo()` method), you need to call `init()` again too! Because in each method ( `start()` and `undo()` ) transition property resets.


## **undo()**
1. ### Description
That method simply gives your animation to play backwards. For example, if you want to make toggle animation effect. In the constructor, your dependent values are backuped, so, they can be used in `undo()` method.

2. ### Syntax
```
// Initializing
let anim = new TrueAnimation(...,...,...);

// Loading transition property value
anim.init();

// Starting an animation
anim.start();

// Backwarding an animation
anim.undo();
```
3. ### Parameters
For now, there is no parameters that this method handles.