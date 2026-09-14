# `src/simulation.ts`

**Purpose:** Owns the in-memory simulation state and coordinates initialization and periodic pet and activity updates.

## Class `Simulation`

**Description:** Central simulation manager for pets, environments, activities, server configuration, and the simulation ticker.

### Properties

- `NUM_INITIAL_PETS`: Number of pets created during initial simulation setup.
- `NUM_INITIAL_ENVIRONMENTS`: Number of environments created during initial simulation setup.
- `pets`: Map of pet names to `PetModel` instances.
- `environments`: Map of environment names to `EnvironmentModel` instances.
- `activities`: Map of activity IDs to `ActivityModel` instances.
- `serverURL`: Base URL used when creating federation views.
- `simulationTickInterval`: Delay in milliseconds between simulation ticks.
- `simulationTicker`: Active interval handle, or `undefined` before the ticker starts.

### Methods

- `constructor(serverURL)`: Stores the server URL used by the simulation.
- `initializeEnvironments()`: Creates initial environments from `data.json` and assigns their background images.
- `initializePets()`: Creates initial pets from available being images and assigns each pet to a random environment.
- `addNewPet(petName, environmentFV, imageSrc)`: Adds a uniquely named pet and registers it with the target environment.
- `addNewEnvironment(environmentName, imageSrc, itemList)`: Adds a uniquely named environment with optional image and items.
- `startSimulationTicker()`: Starts the interval that ticks idle pets and active activities.



