Any given Drawing Type specifies the kinds of text or graphical Elements that might be drawn on it. Each kind of Element is defined as an Asset. 

A `class name` might be an Asset defined for the drawing type `Executable UML Class Diagram` for example.

A `solid dot` might be an Asset defined for an `Executable UML State Machine Diagram`. 

The Asset abstraction makes it possible to define the various presentation characteristics such as font size or color fill that can be used to render any associated Elements defined by that Asset. Thus, all `class names` with the same Presentation will be rendered with a common style.

#### Name
A name that describes the purpose or usage of a text or graphical Element in the context of some Drawing Type.

The name `state name only compartment`, for example, could describe a state on an `xUML state machine diagram` Drawing Type corresponding to a rounded rectangle with a white fill and a `normal: (no dash, width 1, black)` line style.

Or a `transition name` might specify the `p9body: (Palatino, size 9, black ... )` font with a white background.

**Type:** Asset Name, based on Name

### Attributes

No non-referential attributes.

#### Name

**Type:** X, based on String