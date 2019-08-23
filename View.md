# View

Views act as a CoreUI extension point for regular DOM nodes. They are strongly linked to the DOM node they are created with and manage various aspects of its lifecycle, depending on which view features are enabled.
The generic `BMView` class described here is primarily used to implement constraint-based layouts. CoreUI also includes a few specialized subclasses of view that each implement additional functionality on top of the base class.

<!-- TOC depthfrom:2 orderedlist:false -->

- [Creating views](#creating-views)
- [Managing the view hierarchy](#managing-the-view-hierarchy)
- [Layout constraints](#layout-constraints)
    - [Creating layout constraints](#creating-layout-constraints)
        - [Example](#example)

<!-- /TOC -->

## Creating views

Views are created via one of the two factory methods `view()` or `viewForNode(_)`. The newly created view becomes strongly linked to the DOM node it is created with and attempting to initialize a new view for the same DOM node will cause an exception to be thrown.
The view associated to a node can be retrieved by invoking the static `viewForNode(_)` method, passing in the node as a parameter.

```js
const myView = BMView.view(); // Creates a new view and a DOM node for it.

const myView = BMView.viewForNode(document.body); // Creates a view for the given node, if one didn't exist; otherwise it returns the view associated to that node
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