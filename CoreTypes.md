# Core types

CoreUI includes a number of core types and global functions that can be used in a wide variety of situations. They are also used extensively throughout the more complex CoreUI types.

<!-- TOC depthfrom:2 orderedlist:false -->

- [BMInset](#bminset)
- [BMPoint](#bmpoint)
    - [Creating a point](#creating-a-point)
    - [Accessing cartesian coordinates](#accessing-cartesian-coordinates)
    - [Accessing polar coordinates](#accessing-polar-coordinates)
    - [Retrieving alternate representations](#retrieving-alternate-representations)
    - [Testing for equality](#testing-for-equality)
    - [Point maths](#point-maths)
- [BMSize](#bmsize)
    - [Creating a size](#creating-a-size)
    - [Accessing components](#accessing-components)
    - [Testing for equality](#testing-for-equality)
- [BMRect](#bmrect)
    - [Creating a rect](#creating-a-rect)
    - [Accessing properties](#accessing-properties)
    - [Testing for intersection and equality](#testing-for-intersection-and-equality)
    - [Manipulating the rect](#manipulating-the-rect)
    - [Creating transform rects](#creating-transform-rects)
- [BMIndexPath](#bmindexpath)
    - [Creating an index path](#creating-an-index-path)
    - [Properties](#properties)
    - [Testing for equality](#testing-for-equality)

<!-- /TOC -->

## BMInset

BMInset is a class that represents an inset that can be applied to a rectangle or area of the screen. In CoreUI inset objects are for example used to specify insets for Collection View layouts or CSS paddings for views.

To create an insets object, invoke one of the available factory methods:

```js
// Creates an inset by specifying the values of each edge.
let inset = BMInsetMakeWithLeft(10, {top: 15, right: 20, bottom: 25}); 
// Creates an inset with all four edges having the same values.
let inset = BMInsetMakeWithEqualInsets(10); 

// A short-hand constructor is also available, but not recommended because it is not as readable.
let inset = BMInsetMake(10, 15, 20, 25);
```

The various insets are then available through the `left`, `top`, `right` and `bottom` properties of the inset object.

Like many CoreUI primitive types, insets can be duplicated by invoking the `copy()` method.

## BMPoint

BMPoint represents a two-dimensional point. Its main purpose in CoreUI is typically to indicate positions on the screen. It is primarily made up of two numeric properties: `x` and `y` which are cartesian coordinates with arbitrary units. In CoreUI, they almost always represent pixel coordinates.

Points can be copied using the `copy()` method and also support being interpolated as part of an animation. If one of your custom classes has a point property, it is directly animatable using decorators and animation controllers with no additional implementation required.

### Creating a point
```js
// Creates a point with the given cartesian coordinates
let point = BMPointMakeWithX(10, {y: 15}); 
// Short-hand notation for the above function
let point = BMPointMake(10, 15); 

// Creates a point with the given polar coordinates
let point = BMPointMakeWithRadius(50, {angle: Math.PI}); 
```

### Accessing cartesian coordinates
Internally, points are represented by the two `x` and `y` cartesian coordinates. These two properties can be read and set directly.

```js
point.x; // Returns or sets the x coordinate
point.y; // Returns or sets the y coordinate
```

### Accessing polar coordinates
Points can also be manipulated using the two polar coordinates:
 - `r` represents the polar radius, the point's distance from the origin point e.g. `BMPointMake(0, 0)`
 - `t` represents the polar angle, the angle made by the line between the origin point and this point with the X axis
These two coordinates can also be set, which will update the point's cartesian coordinates appropriately.

```js
point.r; // Returns or sets the polar radius coordinate
point.t; // Returns or sets the polar angle coordinate
```

### Retrieving alternate representations
These getters return alternative representations of the given point.
```js
point.stringValue; // Returns a string containing the point's coordinates
point.integerPointValue; // Returns a copy of this point with the coordinate's values truncated to the integer part
point.integerStringValue; // Returns a string containing the point's coordinates truncated to the integer part
```

### Testing for equality
```js
point1.isEqualToPoint(point2); // Returns YES if the points are equal, otherwise returns NO.
```

### Point maths
Points contain several convenience methods performing some usual mathematical calculations involving 2D points. These are also available as global functions taking two points. While the `BMPoint` type itself works with cartesian coordinates, these methods make it easier to work with points in polar coordinates.

```ts
// Returns the distance between two given points on a 2D plane
point1.distanceToPoint(point2) === BMDistanceBetweenPoints(point1, point2) 

// Returns the angle in radians of the line between two given points
point1.slopeAngleToPoint(point2) === BMSlopeAngleBetweenPoints(point1, point2) 
```

## BMSize

Sizes specify a two-dimensional size. In CoreUI, its main purpose, as its name suggests, is to specify sizes for various elements.

Sizes can be copied using the `copy()` method and also support being interpolated as part of an animation. If one of your custom classes has a size property, it is directly animatable using decorators and animation controllers with no additional implementation required.

### Creating a size
```js
let size = BMSizeMake(100, 200); // Creates a size with the given dimensions
```

### Accessing components
```js
size.width; // Returns the width
size.height; // Returns the height
```

### Testing for equality
```js
size1.isEqualToSize(size2); // Returns YES if the sizes are equal, otherwise returns NO.
```


## BMRect

A rect represents a rectangle on a 2D plane. Rects are used often in CoreUI to define the layout properties of various elements such as views and collection view cells. A rect is made up of an origin point and a size. The origin point represents the top-left corner of the rectangle while its size represents how much it expands towards the right and bottom. Rects also have several convenience computed properties for accessing their other coordinates such as the right edge or the center point.

Rects can be copied using the `copy()` method and also support being interpolated as part of an animation. If one of your custom classes has a rect property, it is directly animatable using decorators and animation controllers with no additional implementation required.



### Creating a rect
```js
// Creates a rect with the given origin point and size.
let rect = BMRectMakeWithOrigin(point, {size: size}); 
// Creates a rect by directly specifying the components of the origin and the size.
let rect = BMRectMakeWithX(50, {y: 50, width: 200, height: 160}); 
// Shorthand notation; the values are the same as the factory function above.
let rect = BMRectMake(50, 50, 200, 160); 

// Creates a rect with the given element's bounding client rect.
// This represents the element's position and size relative to the document.
let rect = BMRectMakeWithNodeFrame(document.body); 
```

### Accessing properties
Normally rects are defined as an origin point and a size, but the rect class provides several properties to access derived coordinates. Some of them are read/write and modifying them will cause the origin and size properties to be modified accordingly.

```js
rect.origin; // Returns the origin point
rect.size; // Returns the size

rect.left; // Returns the left edge of the rect. Readonly.
rect.top; // Returns the top edge of the rect. Readonly.
rect.right; // Returns the right edge of the rect. Readonly.
rect.bottom; // Returns the bottom edge of the rect. Readonly.

rect.width; // Returns the rect's width dimension. Readonly.
rect.height; // Returns the rect's height dimension. Readonly.

rect.center; // Returns or sets the rect's center point.
```


### Testing for intersection and equality
As they are used heavily throughout CoreUI, rects support certain operations and tests.
```js
// Returns YES if rect1's origin and size are identical to those of rect2
rect1.isEqualToRect(rect2); 

// Returns YES if the two rects intersect in any point. This method returns YES if the two rects have any edge in common.
rect1.intersectsRect(rect2); 
// Returns YES if the two rects intersect in any point. This method returns NO if the two rects only have an edge or corner in common.
rect1.intersectsContentOfRect(rect2); 
// Returns the rect that is obtained by intersecting rect1 with rect2. If the two rects do not intersect, undefined will be returned.
rect1.rectByIntersectingWithRect(rect2); 

// Returns YES if rect2 is fully contained by rect1.
rect1.containsRect(rect2); 

// Returns YES if the given point is contained within the calling rect.
rect.containsPoint(point); 
// Returns YES if the given point is contained within the calling rect or it is on one of its edges.
rect.intersectsPoint(point); 
```

### Manipulating the rect
In addition to modifying the origin and size properties directly, rects also offer several helper methods to modify them.
```js
// Moves the rect's origin point by the given coordinates
rect.offsetWithX(10, {y: 10}); 

// Shrinks or expands the rect around its center point by the given width and height dimensions
// Positive values shrink the rect while negative values expand it.
rect.insetWithWidth(100, {height: 100}); 
// Applies the insets of the given BMInset object to the rect
rect.insetWithInset(inset); 
```

### Creating transform rects
Transform rects are rects containing a translation and scale that can be applied to elements that should transition between themselves.
A transform rect's origin represents the translation while its size represents the scale.

In this case there are typically two transforms that should be computed and applied.

```js
let transform = rect1.rectWithTransformToRect(rect2); // Returns the transform rect

// In this example, two transform rects are used to transition from one element to another
// First get the element's frames as rects.
let sourceRect = BMRectMakeWithNodeFrame(sourceNode); // The frame of the source element
let targetRect = BMRectMakeWithNodeFrame(targetNode); // The frame of the target element

// Then compute the transform rects
let sourceTransform = sourceRect.rectWithTransformToRect(targetRect);
let targetTransform = targetRect.rectWithTransformToRect(sourceRect);

// Finally use them to set up the animations
// The source node is transforming to the target node so its opacity should be 0 at the end of the animation
Velocity.animate(sourceNode, {
    translateX: sourceTransform.x + 'px',
    translateY: sourceTransform.y + 'px',
    scaleX: sourceTransform.width,
    scaleY: sourceTransform.height,
    opacity: 0
});

// The target node is transitioning from the source node, so it starts with the transforms applied and animates to no transforms
Velocity.animate(targetNode, {
    translateX: ['0px', targetTransform.x + 'px'],
    translateY: ['0px', targetTransform.y + 'px'],
    scaleX: [1, targetTransform.width],
    scaleY: [1, targetTransform.height],
    opacity: [1, 0]
});

```


## BMIndexPath

An index path represents a sequence of indexes that must be followed to reach an object in a series of nested arrays. It can contain as many indexes as needed to reach the given object, but typically in CoreUI only two are used. The first index represents the section to which the object belongs and the second matches the object's position within its section. Index paths are used extensively by Collection View and are an abstractization which allows Collection View to interact with data without defining any particular data storage mechanism. It is up to the underlying implementation to store objects as needed - Collection View always requests index paths corresponding to objects and never access to the data structures themselves.

Index paths also contain an optional reference to the object. In Collection View this is only used to verify the identity of the object and to compute changes in the data structures as they would appear in Collection View. It is not guaranteed that this reference points to the current state of the given object, only that comparing this reference to the current reference will return true when using Collection View's identity comparator.

Index paths can also be copied using the `copy()` method.

### Creating an index path
```js
// Creates an index path with as many indexes as needed
let indexPath = BMIndexPathMakeWithIndexes([0, 5, 13], {forObject: myObject}); 
// Creates an index path with two indexes - typically used when interacting with Collection View
let indexPath = BMIndexPathMakeWithRow(3, {section: 5, forObject: myObject}); 
```

### Properties
The parameters used when constructing index paths are available afterwards as properties.
```js
indexPath.section; // Returns the first index
indexPath.row; // Returns the second index
indexPath.object; // Returns the object reference
indexPath.indexes[i]; // Returns a specific index
```

### Testing for equality
A key feature of index paths is testing for equality. This is used by Collection View to compute data set changes when it is notified of an update. The comparison involves also testing the object references for identity. In this case, the objects are considered to be identical based on arbitrary criteria specified by a callback function and are not required to actually be equal - if they are not equal but they are identical, they are considered to be different states of the same object. There are two types of equalities used for index path:
 - **Strict equality** requires two index paths to have the same indexes and point to identical objects in order to be equal.
 - **Loose equality** requires two index paths to point to identical objects, but they may be in different positions.
 
 ```js
 // Strict equality check with an inline comparator
 firstIndexPath.isEqualToIndexPath(indexPath2, {usingComparator: (object1, object2) => object1.identifier === object2.identifier}); 

// Loose equality check with a comparator reference
 firstIndexPath.isLooselyEqualToIndexPath(indexPath2, {usingComparator: collectionView.identityComparator}); 
 ```

A special export `BMIndexPathNone` may be used in certain cases where a valid index path may not obtained but undefined is not an acceptable value. Typically this is only returned by a handful of CoreUI methods and cannot be used as a valid parameter elsewhere. `BMIndexPathNone` returns `false` when tested for equality against any index path, including itself.