## Create a Tablet

Start off by creating a tablet.

```
from tabletqt.tablet import Tablet
from tabletqt.geometry_types import Rect_Size
from pathlib import Path

pdf_output_path = Path(__file__).parent / "working" / "tablet.pdf"  # Where the output pdf will be saved
tablet_size = Rect_Size(17*72, 22*72) # ANSI C 17x22 inch converted to points (height, width)

tablet = Tablet(size=Rect_Size(17*72, 22*72), output_file=pdf_output_path, drawing_type="xUML state machine diagram",
                            presentation="default", layer="diagram")
```
### Size

The tablet is a finite size, and the idea is to support engineering sheet sizes, though you can choose any size you want.
The size must be specified in points using the Rect_Size named tuple which specifies height and width. The example gives us an ANSI C sheet in landscape orientation. You cannot resize a tablet after it is created.



