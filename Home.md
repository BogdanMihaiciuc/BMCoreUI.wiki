# Introduction to CoreUI

CoreUI is a library that contains various reusable types and functions that may be used either as building blocks forming the basis of UI elements or as helpers for various UI-related tasks. They are built using the latest features of the JavaScript language and also support using in TypeScript projects via a definitions file.

This wiki will cover the basics of using CoreUI classes.

## Index

 - [Core Types](CoreTypes.md)
 - [Animations](Animations.md)
 - [View](View.md)

## Generic information

CoreUI adheres to certain style guidelines which are applied throughout the project. The more important ones are outlined below.

#### Naming conventions

All CoreUI exported types are prefixed with `BM`. This is to avoid naming collisions with other projects as depending on how CoreUI was built, these symbols may be exported to the global object.

Function and method names typically follow the convention of starting with the returned result if there is one, then specifying the action taken and finally the name of the first parameter if there is one e.g.:

```js
rect1.rectByIntersectingWithRect(rect2);
```

When declaring functions and methods, these almost always take at most two parameters:
 - The first parameter, if it exists, is specified in the function's name e.g. `BMInsetMakeWithEqualInsets(_)`.
 - All other parameters are grouped together in an object. The purpose of this is to increase the readability when invoking functions:
 
 Nevertheless, C-style functions are included as alternatives for brevity in some cases.

 ```js
 // C-style function call - it is not clear by just reading this line what each parameter means:
BMRectMake(20, 50, 75, 125);

// Typical CoreUI function - each parameter has a clear label making it easy to tell at a glance which is which:
BMRectMakeWithX(20, {y: 50, width: 75, height: 125});
 ```

An exception is made for methods that are invoked on delegate objects. In this case, the method name always begins with the un-prefixed name of the calling class. The method's first parameter is always the calling object and the remaining parameters use the same convention as described above:
```js
delegate.collectionViewDidSelectCell(this, cell, {atIndexPath: selectedIndexPath});
```

Methods very rarely use overloads. Typically overloading is achieved through different methods whose name varies depending on the first parameter, due to the difficulty in documenting all the possible ways in which a single method may be called while overloaded as well as the difficulty in telling at a glance which overloaded implementation actually gets called. Overloads also incur a runtime penalty as the parameter types have to be verified in order to figure out which overload has been called.
```js
// Regular overloads
const left = 3;
const origin = BMPointMake(left, 0);

// These two calls would essentially use a different implementation, but it's
// not clear at a glance which is which
BMRectMake(left);
BMRectMake(origin);

// CoreUI functions - the "overloaded" functions are actually two different functions so it's clear which is which
BMRectMakeWithX(left);
BMRectMakeWithOrigin(origin);
```

Even when not using typescript, methods have clearly documented types and nullability for the parameters. When all of the properties of the parameters object are nullable, the entire second object may be omitted. Typically, but not always, if the first parameter is optional, all other parameters are optional as well - when only the first parameter is optional, this means that `undefined` has a special meaning for that parameter.

When a parameter is nullable, its description will typically state what happens when the parameter is omitted. In many cases a sensible default is used instead.

Note that CoreUI does not verify types or nullability but failing to adhere to the documented types may lead to problems down the road that might be difficult to debug.

#### Object creation

CoreUI types are typically not instantiated through the `new` operator. Instead, each class provides several factory methods from which it is constructed, either as global functions or as static methods. The purpose of this is again to improve the readability, especially if classes can be constructed in more than one way.

Most classes have at least one initializer method that is invoked immediately after creation. These methods always start with `init`. When classes have more than one initializer, one of them is named the designated initializer and is guaranteed to be invoked by all other initializer methods.

When extending from CoreUI classes and overriding an initializer method, the subclass implementation must invoke the superclass initializer early on in its implementation to ensure that the superclass components are correctly initialized.

#### Error handling

CoreUI methods neither throw nor expect errors to be thrown when invoking other methods for errors that occur during the normal functioning of the application.

If a CoreUI method throws, this often represents a programming error that should be corrected (for example passing in an undefined value to a non-optional parameter) and you should generally not attempt to catch and treat the error at runtime as the CoreUI class that has thrown it will be left in an undefined state and may stop functioning correctly. An error thrown by CoreUI might also indicate a bug in CoreUI itself and you may create an issue on this website if you think you have encountered such a bug.

Some methods may specify additional situations in which they throw, for example if they are invoked with certain combinations of parameter values or if they cannot be invoked at certain times. For example, marking a constraint as active will throw if the views it applies to are not part of the same view hierarchy.

Similarly, CoreUI will never attempt to catch errors thrown by methods it invokes, such as methods on delegate objects. If code within those methods can throw errors normally, it is important to catch and handle these errors before control reaches back to CoreUI. If the thrown error propagates up to CoreUI, it may leave the calling class in an undefined state, preventing it from functioning correctly.