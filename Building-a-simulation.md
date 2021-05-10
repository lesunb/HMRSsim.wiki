A simulation in HMR Sim has 2 important stages:
- **Parse stage**. During this stage the simulation config and map are parsed, creating a Simulation instance. Then the systems definitions to be used  are added to the instance, completing the simulation build.
- **Run stage**. During this stage the simulation instance created is effectively executed.

This page gives details about the **parse stage**. 



A simulation can be defined using a map, programmatically via the configuration object, or both. Maps are XML files defined with the [JGraph](https://github.com/jgraph) library (usually using [diagrams.net](https://app.diagrams.net/)).

# Creating a map
Maps are defined using the JGraph library, usually using [diagrams.net](https://app.diagrams.net/) diagrams. They are saved as compressed `.xml` files. Not all shapes are supported (see [Supported shapes](#supported-shapes)), if you want to use a shape that's not supported you can create a model to parse it (see [Builders and Models](#builders-and-models)). 

## Supported shapes

Currently, supported shapes are:
- From General shapes
    - Rectangles
    - Ellipse
    - Circle
    - Square
    - Arrows (connectors)

- From Floorplans
    - Wall (+ vertical)
    - Wall Corner (any variation)
    - Wall U
    - Room

## Shapes vs Objects
Every shape you draw in the map turns out to be just that: a shape. By default they are immovable in your simulation, like a wall. If your object doesn't need to move or be directly interacted with, you can leave them as that.

To differentiate your shapes, you can add properties to them using the `Edit Data` command in draw.io. With added properties, your shapes become objects and can be moved around, receive commands, etc.

Also, some shapes in the map **don't** turn out to be shapes or objects, but rather **components**. That is the case for those with the `type` property set to `path` or `map-path`, for example.

## Builders and models

> 💡 
> You can export the map file as *uncompressed* xml to help you debug when developing new models.
>

## From map to simulation

The process of creating the simulation starts at `simulator/map_parser.py`. The `build_simulation_from_map` function extracts general information about the window to be created (width, height, title, etc). And the `build_simulation_objects` function creates different shapes/objets from the map.

Another important file in this process is `simulator/models/mxCellDecoder.py`, where the actual supported shapes are created from the xml definition. Notice that shapes and objects are handled separately, but in the end all object has a shape within.