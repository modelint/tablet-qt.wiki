Start off by creating a tablet.

```
from tabletqt.tablet import Tablet
from tabletqt.geometry_types import Rect_Size
from pathlib import Path

pdf_output_path = Path(__file__).parent / "working" / "tablet.pdf"  # Where the output pdf will be saved
tablet_size = Rect_Size(17*72, 22*72) # ANSI C 17x22 inch converted to points

tablet = Tablet(size=Rect_Size(17*72, 22*72), output_file=pdf_output_path, drawing_type="xUML state machine diagram",
                            presentation="default", layer="diagram")
```

