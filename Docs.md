## Overview
HMRS aims to be a light-weight, high-level of abstraction simulator for heterogeneous multi-robot scenarios.
The core of the project is a Discrete Event Simulation engine that controls all systems that make thing happen.

To facilitate the creation of simulation scenarios we are developing the simulator to use [draw.io](https://app.diagrams.net) diagrams as simulation definitions.

Main dependencies of this project are:
- [Sympy](https://simpy.readthedocs.io/en/latest/) - SimPy is a process-based discrete-event simulation framework based on standard Python.
- [Pyglet](http://pyglet.org) - pyglet is a powerful, yet easy to use Python library for developing games and other visually-rich applications on Windows, Mac OS X and Linux.
- [Esper](https://pypi.org/project/esper/) - Esper is a lightweight Entity System for Python, with a focus on performance.

## Architecture

Sympy is the mastermind of this project. A simulation loop controls pyglet and all esper systems that need to be run on every simulation tick.
In the future, we plan to add options to disable the simulation's graphics to allow for very fast simulations.
Sympy also provides the EventStore, where events are made available to reactive systems.

Esper provides an extensible framework for ECS, which is the design pattern of choice in this project. (Almost) every object in a simulation translates to an entity. Entities have a list of **components** attached to them. The **components** are simply data holders. The **systems** are the actors. They query the simulation for specific components and act on them.

Finally, pyglet is used to display graphical information and to provide interaction with the simulation.

## Running a simulation

Simulations are defined as draw.io diagrams. So we start by drawing one. Currently, not many shapes are supported, but we're working on that.
Many simulation scenarios are available at `simulator/resources/map/`.

We also need a config file, `simulation.json`. So far it only accepts a few options. See details below.

The starting point in our simulation is the `simulator/run.py`file. The command is:
```
$ python run.py path/to/simulation.json
```

### Simulation config
Currently configuration options are:

#### `context`: path to the simulation assets (e.g. where the simulation map is)
⚠️ Path is relative to the directory where you launched the simulation.

#### `map`: The file with simulation map (draw.io file)
*default:*: `'map.drawio'`

#### `duration`: [optional]  Duration in seconds of the simulation. After that time the simulation stops.


Related Academic Research
Undergraduate Projects About ECS
* https://trepo.tuni.fi/bitstream/handle/123456789/27593/H%C3%A4rk%C3%B6nen.pdf?sequence=4
* https://www.researchgate.net/publication/305730566_Analysis_of_entity_encoding_techniques_design_and_implementation_of_a_multithreaded_compile-time_Entity-Component-System_C14_library
* https://hbz.opus.hbz-nrw.de/opus45-kola/frontdoor/deliver/index/docId/1932/file/thesis-2019-09-16-final.pdf


ECS and Robotics
* https://ieeexplore.ieee.org/abstract/document/7419017

Simpy
* https://www.cs.ucdavis.edu/~matloff/matloff/public_html/156/PLN/DESimIntro.pdf

Discrete Event Simulation
* https://research.qut.edu.au/future-farming/wp-content/uploads/sites/3/2018/06/Discrete-Event-Simulations-for-Scalability-Analysis-of-Robotic-In-Field-Logistics-in-Agriculture-%e2%80%94-A-Case-Study.pdf
* https://odr.chalmers.se/handle/20.500.12380/301224
* https://www.mathworks.com/videos/understanding-discrete-evehttps://odr.chalmers.se/handle/20.500.12380/301224nt-simulation-part-1-what-is-discrete-event-simulation--1494873178760.html