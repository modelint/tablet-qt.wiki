Draw a Rectangle using the following method:

```
from tabletqt.graphics.rectangle_se import RectangleSE
from tabletqt.geometry_types import Rect_Size, Position

dlayer = tablet.layers['diagram']

RectangleSE.add(layer=dlayer, asset='state name only compartment',
                        lower_left=Position(50, 700), size=Rect_Size(height=20, width=70))
```

The RectangleSE class is a Rectangle Shape Element. When you add an instance, you are putting the draw instructions in the render list of a specific Layer.

In this case, 