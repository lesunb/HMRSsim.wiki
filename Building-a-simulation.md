## Creating a map
Maps are defined as [draw.io](https://app.diagrams.net/) diagrams. They are saved as compressed `.xml` files.

*note:* You can export the file as *uncompressed* xml to help you debugging when developing features related to building the simulation.

### Supported shapes
For the supported shapes, you can edit color, rotation, position and add labels.

**note:** Can't edit label position

Currently, supported shapes are:
- From General shapes
    - Rectangles
    - Ellipse
    - Circle
- From Floorplans
    - Wall (+ vertical)
    - Wall Corner (any variation)
    - Wall U
    - Room

Additionally, you can use the directional connector (General shape) to create `path`and `map-path` objects.

### Shapes vs Objects
Every shape you draw in the map turns out to be just that: a shape. By default they are immovable in your simulation, like a wall. If your object doesn't need to move or be directly interacted with, you can leave them as that.

To differentiate your shapes, you can add properties to them using the `Edit Data` command in draw.io. With added properties, your shapes become objects and can be moved around, receive commands, etc.

Also, some shapes in the map **don't** turn out to be shapes or objects, but rather **components**. That is the case for those with the `type` property set to `path` or `map-path`, for example.

## From map to simulation

The process of creating the simulation starts at `simulator/map_parser.py`. The `build_simulation_from_map` function extracts general information about the window to be created (width, height, title, etc). And the `build_simulation_objects` function creates different shapes/objets from the map.

Another important file in this process is `simulator/models/mxCellDecoder.py`, where the actual supported shapes are created from the xml definition. Notice that shapes and objects are handled separately, but in the end all object has a shape within.