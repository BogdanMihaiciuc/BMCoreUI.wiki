# View

Views act as a CoreUI extension point for regular DOM nodes. They are strongly linked to the DOM node they are created with and manage various aspects of its lifecycle, depending on which view features are enabled.
The generic `BMView` class described here is primarily used to implement constraint-based layouts. CoreUI also includes a few specialized subclasses of view that each implement additional functionality on top of the base class.

<!-- TOC depthfrom:2 orderedlist:false -->

- [Creating views](#creating-views)
- [Managing the view hierarchy](#managing-the-view-hierarchy)
- [Layout constraints](#layout-constraints)
    - [Creating layout constraints](#creating-layout-constraints)
        - [Example](#example)
- [Working with the layout process](#working-with-the-layout-process)
    - [Intrinsic sizes](#intrinsic-sizes)
        - [Compression and Expansion resistances](#compression-and-expansion-resistances)
    - [Layout queues](#layout-queues)
- [Responsive layouts](#responsive-layouts)
- [Layout Variables](#layout-variables)

<!-- /TOC -->

## Creating views

Views are created via one of the two factory methods `view()` or `viewForNode(_)`. The newly created view becomes strongly linked to the DOM node it is created with and attempting to initialize a new view for the same DOM node will cause an exception to be thrown.
The view associated to a node can be retrieved by invoking the static `viewForNode(_)` method, passing in the node as a parameter.

```js
// Creates a new view and a DOM node for it.
const myView = BMView.view(); 

// Creates a view for the given node, if one didn't exist
// Otherwise it returns the view associated to that node
const myView = BMView.viewForNode(document.body); 
```

## Managing the view hierarchy

Just like regular HTML elements, views are grouped in a hierarchy - each view can contain zero or more subviews and each view can have at most one parent, called the superview. A view that has no parent and at least one subview is considered to be the root view of its layout hierarchy. The root view manages the layout for its entire hierarhcy.

Views do not automatically create the hierarchy based on the hierarchy of the DOM nodes they are created with. Instead, the hierarchy has to be created separately for views. It is not required for a view whose DOM node is a child of another view's DOM node to be a subview of that view - a page can contain several root views.

Because a view can be logically represented by more than a single DOM node, all views have a property called `contentNode` that can be a descendant of the DOM node with which the view was created. Whenever a subview is added to a view, its DOM node will be attached to the superview's `contentNode`.

```js
// Adds view2 as a subview of view1
// This will cause view2's DOM node to be detached from its current parent and attached to
// view1's content node
view1.addSubview(view2, {toPosition: 0});

// The same as above
view2.addToSuperview(view1, {toPosition: 0});

// Returns all direct descendants of view1
const subviews = view1.subviews;

// Tests whether a view is a subview of the given view or any of its descendants
const isDescendant = view2.isDescendantOfView(view1);

// Returns all descendants of view1
const descendants = view1.allSubviews;

// Returns the root view of view1's hierarchy
const root = view1.rootView;

// Detaches view2's DOM node from the document and removes it as a subview of view1
view1.removeSubview(view2);

// The same as above
view2.removeFromSuperview();
```

## Layout constraints

Layout constraints make it possible to specify rules that a layout should conform to. These are then used by the CoreUI layout engine to compute a layout that satisfies all of the constaints affecting the views within a view hierarchy.

A layout constraint is a mathematical equality or inequality between two layout attributes on a view that takes the form of:
```
view1.attribute1 = multiplier * view2.attribute2 + constant
```
where the equals sign can be replaced with an inequality sign as needed.
Note that despite looking like an assignment statement, the constraint expression is a mathematical equation and the layout
system may choose to modify either side (or even both) of the equation to fulfill the constraint's requirements.

There are four types of layout constraints: vertical position, horizontal position, width and height. 
Each of them controls a specific aspect of a view's layout. A view must have constraints which clearly define all four of those
attributes for the layout system to be able to size it and position it correctly.
Additionally, constraints having an attribute of a type on the left hand side of the equation can only have an attribute of the same type on the right hand side.
In other words, for example, a view's vertical positioning can only depend on the vertical positioning of another view and not on its horizontal positioning or its size.
For views that have intrinsic sizes, the sizing constraints are optional as the intrinsic sizes of the views will be used by default as size constraint inequalities.

Constraints may also have a priority value assigned to them. All constraints with a priority value lower than `BMLayoutConstraintPriorityRequired` are considered
optional. The layout system will try to fulfill them, but it does not guarantee that it will do so and optional constraints may be ignored if it is needed to do so to fulfill
the required constraints. When an optional constraint cannot be fulfilled, the layout system may nevertheless attempt to change the values of the attributes so that they are
as close as possible to fulfill the optional constraint without breaking the required constraints.

### Creating layout constraints

Layout constraints are created via the static `constraintWithView(_, {attribute, relatedBy, toView, secondAttribute, multiplier, constant, priority})` method, passing in the two views with the attributes that should be linked. If the second view and its attribute are omitted, the constraint will be created between the first view and the constant value.

Alternatively, each view has a property representing each of the layout constraint attributes that can be used to simplify the creation of constraints.

Note that when a constraint is created, it added to both views it affects, but is initially inactive. In order for it to affect the layout, the constraint must be activated by setting its `isActive` property to `YES`.

#### Example
In the following example, the page is split up into two halves via layout constraints:
```js

// Create the views
const rootView = BMView.viewForNode(document.body);
const leftView = BMView.view();
const rightView = BMView.view();

// Set up the hierarchy
leftView.addToSuperview(rootView);
rightView.addToSuperview(rootView);

// Create a constraint that makes the two views have equal width
BMLayoutConstraint.constraintWithView(leftView, {attribute: BMLayoutConstraintAttribute.Width, relatedBy: BMLayoutConstraintRelation.Equals, toView: rightView, atrtibute: BMLayoutConstraintAttribute.Width, multiplier: 1, constant: 0, priority: BMLayoutConstraintPriorityRequired}).isActive = YES;

// Because the syntax above is quite verbose, layout attributes can be used to simplify constraint creation
// Create constraints that make the two views as tall as their superview
leftView.height.equalTo(rootView.height).isActive = YES;
rightView.height.equalTo(rootView.height).isActive = YES;

// Constraints for the vertical position
leftView.top.equalTo(rootView.top).isActive = YES;
rightView.top.equalTo(rootView.top).isActive = YES;

// Constraints for the horizontal position
leftView.leading.equalTo(rootView.leading).isActive = YES;
leftView.trailing.equalTo(rightView.leading).isActive = YES;
rightView.trailing.equalTo(rootView.trailing).isActive = YES;    
```

## Working with the layout process

A view's position and size relative to its superview are controlled by the view's `frame` property, which is a rect. This property can be assigned to directly, which will cause the view's layout to change accordingly. Note that if that view's layout is normally controlled by layout constraints, the next time the layout process runs, that view's position and size will be reset to the ones defined by the constraints.

After the constraints have been set up, it is possible to change the layout at runtime by adding new constraints or removing previously created constraints. In addition to this, constraints have three properties that can be modified after creation - `constant`, `priority` and `isActive`. Whenever any such changes occur, the layout will update automatically. Internally, each view has a `needsLayout` property that can be set to `YES` to let the layout system know that something has changed with that view's layout and it should re-run the layout operation. That property is set to `YES` whenever any of the changes detailed above occur. As there may be several layout updates about to occur, the layout is not immediately updated; instead a layout update is scheduled to run after the current event has been handled.

Although the layout updates automatically whenever changes occur, developers can force a layout update by invoking the `layoutIfNeeded()` method on a view whose layout has been invalidated. The layout operation will occur synchronously so that when the method returns, the new layout has been fully computed.

The result of running a layout operation is assigning a new frame to every view of a layout hierarchy. Because of this, running the `layoutIfNeeded()` method while an animation context is active will cause the layout update to be animated as the `frame` property of views is animatable.

### Intrinsic sizes

Views have the ability to specify an *intrinsic size* which represents the optimal size at which to display a view based on its contents, so that none of that content is obstructed. The default view class normally does not expose any intrinsic size, but there are several ways to make use of this functionality:
 * Set the value of the `supportsAutomaticIntrinsicSize` property to `YES`. This will cause the view to determine its intrinsic size on its own based on the HTML content within the view's node.
 * Subclass `BMView` and override the `supportsIntrinsicSize` getter to return `YES` and the `intrinsicSize` getter to return the appropriate intrinsic size. This is appropriate for views whose size cannot be purely determined from the HTML contents, such as views that use a canvas element and perform their own drawing.

When implementing a custom intrinsic size, it is important to note that the layout process runs in several steps:
 1. The layout process asks each view for its intrinsic size and the solves the horizontal part of the layout
 2. A width is assigned to each view
 3. For views whose assigned width is less than the one reported by their intrinsic size, the layout process will request an intrisic size that should match the new width requirement
    * This will again invoke the `intrinsicSize` getter, but the view will have a `requiredWidth` property specifying the new requirement
 4. The layout process solves the vertical part of the layout
 5. A frame is generated and assigned to each view

Just like with the other layout properties, the intrinsic size of a view can change at runtime and trigger a layout update, for example if the text within a view changes. Whenever this happens, the `invalidateIntrinsicSize()` method must be invoked on the views whose intrinsic size changes, regardless of whether it is using automatic intrinsic size or a custom intrinsic size calculation. For views whose intrinsic size has not been invalidated, the layout system will in many cases not invoke the `intrinsicSize` getter at all. Similar to changing other layout properties, when invalidating a view's intrinsic size, the layout process does not run synchronously, instead a layout operation is scheduled to run afterwards in case other parts of the layout change at the same time.

#### Compression and Expansion resistances

When views specify an intrinsic size, that intrinsic size is transformed into a set of layout constraints that are used to obtain the final layout. For example, for a view whose intrinsic width is 200 and its intrinsic height is 100 the following two pairs of constraints are created:

```js
// Width constraints
view.width >= 200 // compression resistance
view.width <= 200 // expansion resistance

// Height constraints
view.height >= 100 // compression resistance
view.height <= 100 // expansion resistance
```

If these constraints were all required, the only value satisfying them would be exactly the intrinsic size reported by the view. However by default, the intrinsic size is optional and `BMView` has two properties to control this:
 * `compressionResistance` controls how much the view resists being assigned a size that is smaller than its reported intrinsic size. This correponds to the priority for the first set of constraints in the pairs above. The default value for this property is `750` for new views.
 * `expansionResistance` controls how much the view resists being assigned a size that is greater than its reported intrinsic size. This corresponds to the priority for the second set of constraints in the pairs above. The default value for this property is `250` for new views.

This means that by default, views will prefer being expanded versus compressed. This is particularly important for layouts that would be ambiguous - that means that the layout system cannot produce a single set of values for a set of layout constraints. Take for example two views - view1 and view2 - that both have an intrinsic width of 200 and must fit in their container one next to the other. If the container were resized to be below 400 width, the layout system wouldn't know which of the two views to compress because they both have the same compression resistance. It may choose either of them of both. However, this can be made explicit by setting, for example, view1's compression resistance to less than 750; the layout system will the prefer compressing view1 when the container shrinks in this way.

### Layout queues

When using automatic intrinsic sizes, measuring a view's intrinsic size causes a reflow because the first step consists of setting its node to have an `auto` width and height and then the calculated size is read from that node. For a particular view hierarchy, the layout system already batches together updating the CSS for all views and then separately reading the updated layout to minimize reflows. However a page can contain several view hierarchies each running its own separate layout process so it is important to coordinate the layout processes such that style updates and reads are batched across all of the view hierarchies. This particularly important when there are a lot of separate view hierarchies that update at the same time, for example when scrolling in a collection view.

To achieve this, whenever the layout is invalidated for a view hierarchy, the pending layout update is added to a layout queue - a `BMLayoutQueue` object to which each view has a reference. Normally, when creating a new view, it uses a shared global layout queue, but new layout queues can be created via the static `layoutQueue()` static method and assigned to the root view's `layoutQueue` property. When a view begins a layout pass, all other views using that same layout queue will also run a layout pass at the same time, if their layout had been invalidated.

## Responsive layouts

Views and layout constraints have several properties that support variations - that is, the ability to give that property a different value based on the dimensions of the viewport. The requirements that the viewport should satisfy in order for a particular property value to take effect are specified via a `BMLayoutSizeClass` object. CoreUI supplies a few pre-defined size classes for common use cases as static methods on the `BMLayoutSizeClass` class. These are:
 * `phoneSizeClass()`
 * `phoneSizeClassWithOrientation(_)`
 * `tabletSizeClass()`
 * `tabletSizeClassWithOrientation(_)`

Custom size classes can be defined via a static method and can contain any requirement related to the maxium width, maximum height, maximum diagonal or the screen orientation:
```js
const sizeClass = BMLayoutSizeClass.layoutSizeClassWithMaximumWidth(300, {maximumHeight: 300, maximumDiagonal: 424, orientation: BMLayoutOrientation.Landscape})
```

These size classes can then be used to specify variations for the properties this functionality. The `BMView` class itself supports a few properties with variations, such as `opacity` or `contentInsets`. However most of the time variations will likely be set on layout constraints. Layout constraints support variations for the `constant`, `priority` and `isActive` properties. On both views and layout constraints, the syntax for defining these variations follows the same pattern:

 * `setProperty(_, {forSizeClass})` is used to define or overwrite a variation, where "Property" is the capitalized name of the property for which a variation is created. For example, the method to add a variation for the `constant` property would be `setConstaint(_, {forSizeClass})`.
 * `removePropertyVariationForSizeClass(_)` is used to remove a previously defined variation.
 * `hasPropertyVariationForSizeClass(_)` is used to check whether a variation has been created on a property for a given size class.

Just like with setting the properties directly, changing variations will automatically invalidate the layout if the variation that was changed affects the current layout.

The value of the property is used as a fall-back for when none of the variations match the current viewport.

The example below shows how to add a constant variation to a constraint:
```js
// Set the width of view1 to 300
const constraint = view1.width.equalTo(300);
// Mark the constraint as active
constraint.isActive = YES;

// Create a variation that makes the view smaller on phones
// On larger screens, the default value of 300 is used as a fall back
constraint.setConstant(200, {forSizeClass: BMLayoutSizeClass.phoneSizeClass()});
```

By using variations for the `isActive` property, it is possible to have a set of constraints that only affects the layout on some types of screens.

When multiple variations can be active for a given device, CoreUI will assign a matching priority to each size class so that the variation for the size class that most closely matches the viewport will take priority over the others.

## Layout Variables

Often, when designing applications, there are certain sizes that are used throughout the application, such as the distance between controls or the spacing between content and the edges of the screen. Often, these sizes have varying dimensions based on the device on which the application runs so for example the distance between controls can be 24 pixels on tablets and 16 pixels on phones. When creating the layout using CoreUI the developer would normally directly assign these values to the various constraints as well as their variations.

To make it easier to work with these types of values, CoreUI supports layout variables, which are strings representing these standard dimensions. These variables can then be used in place of specific values for the `constant` property on layout constraints. Layout variables can also be used in variations for the constant attribute. CoreUI will resolve the appropriate numeric value for these variables when computing the layout. 

Layout variables are defined globally on the `BMView` class via static methods:

```js
// Registers a layout variable named "controlSpacing" and another one named "textSpacing"
BMView.registerLayoutVariableNamed('controlSpacing', {withValue: 24});
BMView.registerLayoutVariableNamed('textSpacing', {withValue: 8});

// Create a layout constraint using that layout variable
const constraint = view1.leading.equalTo(view2.leading, {plus: 'controlSpacing'});
// Directly set the constant to a different variable
constraint.constant = 'textSpacing';
// Create a variation on the constant using a layout variable
constraint.setConstant('controlSpacing', {forSizeClass: BMLayoutSizeClass.tabletSizeClass()});

// Unregister the text spacing layout variable
BMView.unregisterLayoutVariableNamed('controlSpacing');
```

Additionally, layout variables themselves support variations, so each layout variable can have a different value based on the device on which the application runs:

```js
BMView.registerLayoutVariableNamed('controlSpacing', {withValue: 32});

// Create variations for the variable
BMView.setLayoutVariableValue(24, {named: 'controlSpacing', inSizeClass: BMLayoutSizeClass.tabletSizeClass()});
BMView.setLayoutVariableValue(16, {named: 'controlSpacing', inSizeClass: BMLayoutSizeClass.phoneSizeClass()});

// Remove the tablet variation
BMView.removeVariationForLayoutVariableNamed('controlSpacing', {inSizeClass: BMLayoutSizeClass.tabletSizeClass()});
```