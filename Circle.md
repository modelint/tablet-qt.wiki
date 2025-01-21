Why not an ellipse? No need for them at the moment.  Maybe later if some notation requires it.

### Identifiers
1. Name

### Attributes

#### Radius

A distance specified in Points. Must be greater than zero.

**Type:** Non Zero Distance, based on Points

#### Center

Position relative to the Symbol bounding box. Note that it can never be 0,0 since the radius will always expand the bounding box to fit the circle. If, for example, the circle is at the bottom of the bounding box, it's x coordinate wil be zero, but its y coordinate must be the radius value.

**Type:** Non Zero Position