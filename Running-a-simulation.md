# Loading the Simulation

There is some work to be done before running any simulation. First, you need to make sure to have all your necessary components and systems. Then you need the map file, and a `simulation.json` config file. After that, you need to load all these different parts in the simulator before running the simulation.

## Loading components

Components are defined as classes. They should all live on the `/simulator/components/` directory. When the simulation objects are being created from the map, the [`dynamic_importer.py`](https://github.com/gabrielsr/HMRSsim/blob/master/simulator/dynamic_importer.py) will dynamically make all `.py` files available as components for the simulation.    
It suffices to create a Python file in the `simulator/components/` folder following guideline 1 bellow to define and have a usable component.

> ℹ️ Components guidelines
>
> 1. All components must export a `class` with the same name as the component file.
> 2. To use a component on a simulation, add an attribute to your object with the key `component_<componentName>` and as a value, an array of arguments > to the component's constructor. This array needs to be JSON parsable (e.g. follow [JSON syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON#Full_JSON_syntax)).
> 3. The Position and Collision components are inferred from the object's shape and position on the map.
> 4. To remove the Collision component of an object (making it not collidable), add a property `collidable` to is, with value `False`.

## Loading Maps

To load a simulation map, simply instantiate a new `Simulator` class, passing the path to the `simulation.json` file to the constructor. That will create the simulation from the designated map. At this point, the simulation is NOT yet ready to run, because we need to load the systems.

## Loading systems

Components by themselves don't do much. So you need to load systems into the simulator to make things interesting. To do that, we defined the systems that will be used in our simulator on the `run.py` file, and then add them to the simulator using the `simulator.add_system` and `simulator.add_DES_system` methods. The `add_system` method is to be used with `esper` systems (e.g. systems that run on every clock tick), for example the Movement and Collision systems. The `add_DES_system` method is to be used with DES systems (or simpy systems), and they don't run on every clock tock, but typically handle events.    
Note also that some systems, for example the `Script system`, might require extra steps to be initialized. Be as it may, **always use the system's process function** as the argument for `add_system` and `add_DES_system`.

## Loading Seers

Seer is the plugin-based system to extract information from the simulation. In reality they work as part of a DES system, the Seer system. To define Seers, you only need a function that accepts a single argument, a `message`, which is a JSON object with a partial snapshot of the simulation (specifically, it's a delta from the previous snapshot of the simulation). Except for the very first message, which contains information about the simulation map.

To load Seers you initiate the Seer system, like in the example below.

```python
process_function = Seer.init([my_seer_consumer], 0.5) # 0.5 is the time between consecutive messages
simulator.add_DES_system(process_function)
```

And that's it. Now you're simulation is ready to run!    
The method that runs a simulation is `simulator.run()`


