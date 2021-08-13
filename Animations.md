# Animations

Animations are a major part of CoreUI and most of its classes have been created with animations in mind. Internally, CoreUI uses [Velocity.js](velocityjs.org) for animations but has an abstraction layer built atop of it. Its purpose is to allow class properties to be marked as animatable and enables an easier to use animation syntax. While they will be detailed in this document, when working only with the built-in classes, it is typically not needed to know how the animation engine works and many methods create and manage their own animations, but the engine has been made in such a way that other classes can easily integrate with it.

<!-- TOC depthfrom:2 orderedlist:false -->

- [Animation basics](#animation-basics)
- [Supporting CoreUI animations](#supporting-coreui-animations)
    - [Animatable types](#animatable-types)
    - [Animation decorators](#animation-decorators)
    - [BMAnimationController](#bmanimationcontroller)
        - [Obtaining an animation controller](#obtaining-an-animation-controller)
        - [Registering an animation with the controller](#registering-an-animation-with-the-controller)

<!-- /TOC -->

## Animation basics
Running an animation on an animatable property is as simple as modifying its value while an animation context is active.

Animation contexts are created globally and affect all animatable properties modified while they are active, until they are applied. An animation context is created by invoking the global `BMAnimationBeginWithDuration()` function and applied by invoking the global `BMAnimationApply()` function. Inbetween those two calls, whenever any animatable properties are updated, they will smoothly transition to the new value, using the animation settings of the current context.

Optionally, the `BMAnimationApplyBlocking()` may be used to apply the animation while cancelling any animations currently in progress on any element affected by the current animation context.

```js
// This example modifies a view's frame with an animation
let view = BMView.viewForNode(document.getElementById('myView'));

// The second parameter of this method is an object containing almost all of Velocity.js's supported properties
BMAnimationBeginWithDuration(300, {easing: 'easeInOutQuad'});
view.frame = BMRectMakeWithX(50, {y: 50, width: 300, height: 300});
BMAnimationApply();
```

Alternatively, you may use the block syntax to animate properties in a single call.
```js
// This example modifies a view's frame with an animation
let view = BMView.viewForNode(document.getElementById('myView'));

BMAnimateWithBlock(() => {
    view.frame = BMRectMakeWithX(50, {y: 50, width: 300, height: 300})
}, {duration: 300, easing: 'easeInOutQuad'});
```

Finally, the functions `BMAnimationApply()`, `BMAnimationApplyBlocking()` and `BMAnimateWithBlock()` all return a promise that resolve when the entire animation finishes running. This makes it easy to perform work that depends on the animation finishing or chaining animation while avoiding the typical callback hell of older javascript versions.
```js
// This code is expected to be run within an async function
// This animation draws attention to a view by making it bigger and then returns it to its original size
let view = BMView.viewForNode(document.getElementById('myView'));

let initialFrame = view.frame.copy();
let attentionFrame = initialFrame.copy();
attentionFrame.insetWithWidth(-100, {height: -100});

// Now animate to the attention frame
await BMAnimateWithBlock(() => view.frame = attentionFrame, {duration: 150, easing: 'easeInQuad'});
// When that animation finishes, animate back to the initial frame
BMAnimateWithBlock(() => view.frame = initialFrame, {duration: 150, easing: 'easeInOutQuad'});
```


## Supporting CoreUI animations

Most CoreUI classes have several properties that are animatable. This is indicated in the description of the properties. All animatable properties support being animated using animation contexts as described above.

### Animatable types

In CoreUI, an animatable type is a type that can be animated from one value to another. In TypeScript, this is achieved by implementing the `BMAnimating` interface that ships with the CoreUI definitions file. In JavaScript, any type that implements the `interpolatedValueWithFraction(_, {toValue})` method is animatable.

### Animation decorators

Class properties that are of an animatable type can be made animatable in TypeScript by using one of the two `@BMAnimatable` and `@BMAnimatableNumber` decorators. These may be applied to properties to easily make them animatable as long as they are numbers or types that implement the `BMAnimating` interface. For animatable properties, classes need only specify what happens when the property is updated; CoreUI handles storage, detecting animation contexts and setting up value interpolation. In particular, marking a property as animatable in this way will cause the class to gain an underscore-prefixed property of the same name that is used internally for storage.
```ts
class MyClass {
    // To use animation decorators, a class must have a `node` property that will be used when registering the property.
    node: DOMNode;

    // The annotation marks the backgroundColor property as animatable with CoreUI.
    // Setting this property while an animation context is active will cause this
    // change to be animated without any other code required
    @BMAnimatable
    set backgroundColor(value: BMColor) {
        this.node.style.backgroundColor = value.RGBAString;
    }

    setBackgroundColorAnimated(color: BMColor): void {
        BMAnimateWithBlock(() => this.backgroundColor = color, {duration: 300});
    }
}
```

### BMAnimationController
The new controller class makes it easy to integrate with the CoreUI animation engine and is the recommended way to integrate with the animation engine in environments where decorators are not supported or if animating the property is more complex than can be achieved using only a single animatable type. Animation subscribers provide methods to automatically interpolate values or even update their target's properties. They work with standard CSS/Velocity.js properties, numeric properties, `BMAnimating` properties or even arbitrary properties.

The animation decorators make use of animation controllers behind the scenes.

Animation controllers are attached to an existing animation context and always reference a DOM node which will be animated.

#### Obtaining an animation controller

Animation controllers are not created using a constructor or factory function, instead they are created by the current animation context. The current animation context, if any can be retrieved by invoking the global `BMAnimationContextGetCurrent()` function. From that, the `controllerForObject(_, {node})` method should be invoked to retrieve or create the animation controller associated with a given object. Typically that object is the calling object.

```js
// Retrieve the current animation context. 
// Note that this will be undefined if there is no current animation context.
let context = BMAnimationContextGetCurrent(); 

if (context) {
    // Obtain an animation controller. If this object has previously requested 
    // an animation controller from this animation context, the previous instance will be returned
    let controller = context.controllerForObject(this, {node: document.body});
}
```

#### Registering an animation with the controller

The animation controller can be used to register various animations that will run with the current context's settings. Unless specified, the animations will affect the node that was specified when requesting the animation controller.

```js
// Register an animation that will horizontally scale the node to twice its regular size
controller.registerBuiltInProperty('scaleX', {withValue: 2});

// Register an animation that will apply to several CSS properties
controller.registerBuiltInPropertiesWithDictionary({scaleX: 2, scaleY: 2});

// Register an animation that will run on the given animatable property. 
// This property is expected to exist on the object that was used when requesting 
// the animation controller. Note that the starting value is optional and 
// will use the property's current value if not specified.
controller.registerAnimatableProperty('backgroundColor', {starting: BMColorMakeWithString('yellow'), targetValue: BMColorMakeWithString('red')});

// Register an animation that will run on the given number property. 
// This property is expected to exist on the object that was used when requesting the animation controller. 
// Note that the starting value is optional and will use the property's current value if not specified.
controller.registerOwnProperty('fraction', {starting: 1, targetValue: 2});

// Register an animation that will run with a custom interpolation. In this case, a callback function 
// will be repeatedly invoked, receiving information about the animation progress. Two optional starting 
// and target values may be specified together and will be interpolated by CoreUI and passed to the callback function. 
// In this case, the property is not expected to exist on the controller's object.
controller.registerCustomProperty('example', {withHandler: (fraction, value) => {
    document.body.style.boxShadow = `0px 0px ${value}px rgba(0, 0, 0, ${fraction})`;
}, startingValue: 0, targetValue: 4});
```

The following example shows how to make a property animatable using an animation controller.

```ts
class MyClass {
    _myProperty: number;
    get myProperty(): number {
        return this._myProperty;
    }
    set myProperty(value: number) {
        const animation = BMAnimationContextGetCurrent();
        if (animation) {
            // If animation context is active obtain the animation controller for this object
            const controller = animation.controllerForObject(this, {node: document.body});
            // Then use it to register an animation for the myProperty property
            controller.registerOwnProperty('myProperty', {targetValue: value});
        }
        else {
            // Otherwise just set the value
            this._myProperty = value;
        }
    }
}
```
