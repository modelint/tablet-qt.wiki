Welcome to the tablet-qt wiki!

TabletQt is an intermediate graphics rendering layer intended to support the generation of model diagrams such as UML or SysML.

The original Tablet was implemented on top of the Cairo graphics library.

TabletQt, as you might guess, uses the Qt library instead with the PyQt bindings.

Both Tablet implementations serve the same purpose with basically the same functionality.

The idea is to insulate a model drawing application, such as my Flatland, from the implementation specifics of any
particular graphics library.

Consequently, the Flatland application isn't affected by the migration from Cairo to Qt.
Flatland simply requests a rectangle or text placement at some location on the Tablet with
various style options and tablet interacts with the graphics library to get it done.