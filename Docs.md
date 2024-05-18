# UAV Collision Avoidance Documentation

## Overview

This documentation provides a detailed overview of the classes defined in the UAV Collision Avoidance project. Each class is described with its purpose, attributes, and methods.

---

## File: `main.py`

### Function: `main()`

**Description**: 
Entry point of the application. Acts as outer runner for the app.

---

## File: `src/main.py`

### Function: `main()`

**Description**: 
Proper entry point of the application. Begins QtApplication. Parses arguments and starts the appropriate simulation mode.

#### Methods:
- `run_simulation_tests(test_number : int)`: Handles concurrent test running.

---

## File: `src/version.py`

### Function: `get_version()`

**Description**: 
Parses current app version from `pyproject.toml` file.

---

## File: `src/simulation/simulation.py`

### Class: `Simulation`

**Description**: 
The primary class responsible for conducting simulations. It can operate in two basic modes:
- **realtime**: Creates a user interface and conducts a simulation that mimics real-time conditions.
- **headless**: Conducts a simulation without real-time imitation.

The `Simulation` class is responsible for generating test cases, conducting series of tests, creating and exporting data sets, as well as plotting the paths of UAVs. Derived Simulation- classes are created within the object of this class using composition.

#### Attributes:
- `simulation_id`: Identifier of the simulation.
- `hash`: Unique hash string for the simulation.
- `headless`: Flag representing if the simulation does not contain user interface.
- `tests`: Flag representing if the simulation will run tests.
- `simulation_time`: Time that should be simulated [s].
- `aircrafts`: List of simulated aircrafts.
- `state`: State of the simulation.
- `imported_from_data`: Flag representing if the simulation was loaded from file.
- `simulation_data`: Contains simulation data structure if loaded from file.

#### Methods:
- `__init__(self, id, initial_position)`: Initializes a new simulation instance without initializing state and aircrafts.

---

## File: `src/simulation/simulation_physics.py`

### Class: `SimulationPhysics`

**Description**: 
Enables the creation of a thread responsible for simulating physics, tracking vehicle locations, and performing operations on them over time. It imitates physical laws affecting physical bodies through the use of differentiation.

---

## File: `src/simulation/simulation_adsb.py`

### Class: `SimulationADSB`

**Description**: 
Enables the creation of a thread responsible for simulating the ADS-B (Automatic Dependent Surveillance-Broadcast) system. Manages the onboard computers (FCC) of UAVs to send collision avoidance data when necessary.

---

## File: `src/simulation/simulation_state.py`

### Class: `SimulationState`

**Description**: 
Stores the current state of the simulation - variables accessible to all components of the program. It supports both realtime and headless simulations.

---

## File: `src/simulation/simulation_settings.py`

### Class: `SimulationSettings`

**Description**: 
A static class that stores constants used in the program and the initial simulation data.

---

## File: `src/simulation/simulation_widget.py`

### Class: `SimulationWidget`

**Description**: 
Enables the creation of a user interface - an interactive window that visualizes the simulation process, allowing the tracking of a selected vehicle and modification of its flight plan.

---

## File: `src/simulation/simulation_render.py`

### Class: `SimulationRender`

**Description**: 
Enables the creation of a thread responsible for refreshing the simulation window in the `SimulationWidget`.

---

## File: `src/simulation/simulation_fps.py`

### Class: `SimulationFPS`

**Description**: 
Provides an interface for counting and displaying the number of frames generated per second during a realtime simulation.

---

## File: `src/simulation/simulation_data.py`

### Class: `SimulationData`

**Description**: 
Allows tracking of data related to the simulation, which is necessary for loading and generating tests.

---

## File: `src/aircraft/aircraft.py`

### Class: `Aircraft`

**Description**: 
Represents a simulated UAV. It creates its components using composition - objects of the `AircraftFCC` and `AircraftVehicle` classes.

---

## File: `src/aircraft/aircraft_fcc.py`

### Class: `AircraftFCC`

**Description**: 
Represents the onboard computer of a UAV. Tracks its planned route and sets the appropriate flight parameters.

---

## File: `src/aircraft/aircraft_vehicle.py`

### Class: `AircraftVehicle`

**Description**: 
Represents the UAV as a physical object. Stores information about its position in space and speed, as well as the size of the UAV and its inertia.

---

## Contribution Guidelines

Before contributing, please check [CONTRIBUTING.md](https://github.com/mldxo/uav-collision-avoidance/blob/main/CONTRIBUTING.md).

Contributions to the project are welcome. Please follow these steps:
1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Submit a pull request with a clear description of your changes.

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details.

---

For more information, visit the [GitHub repository](https://github.com/mldxo/uav-collision-avoidance).
