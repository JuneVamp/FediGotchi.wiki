# FediGotchi Wiki

Welcome to the **FediGotchi wiki!**

This wiki documents the project so that the codebase is easier to understand, navigate, and modify.

It is recomended to start at [explainations section](https://github.com/JuneVamp/FediGotchi/wiki/How-does-it-all-work)

## Wiki Sections

- [Models](Models): In-memory entities and simulation state.
- [Network Federation Views](Network): Remote entity references and federation requests.
- [Routes](Routes): Hono API endpoints and request/response behavior.
- [Pet Systems](Systems): Pet activity, decision, communication, relationship, and simulation systems.
- [Views](Views): Serializable data contracts shared by the API.
- [Data](Data): Static activities, items, and environments.

## Project Structure

The project is divided into two main parts:

* **Server** — the main project code and simulation
* **Client** — the frontend, located on the `client` branch

### Server

The main server-side project code is located in the `src` directory. It is structured as follows:

```text
src/
|- models/
|- network/
|- routes/
|- systems/
|- views/
|- app.tsx
|- simulation.tsx
```

### [`models/`](Models)

Contains the main classes that are instantiated to keep track of the project's data and simulation state.

These models represent the entities that exist within the simulation and contain their current state.

### [`network/`](Network)

Contains the **Federation Views (FVs)**.

FVs allow models to communicate asynchronously across multiple servers. They can call asynchronous functions to retrieve data from, or send data to, a model running on another server.

This is the main layer responsible for communication between different FediGotchi servers.

### [`routes/`](Routes)

Contains the **Hono routes** that receive requests made by the FVs.

Routes process incoming requests, redirect them to the appropriate models, and return a response when necessary.

The general flow is:

```text
     FV <-------|
      ↓         |
    HTTP        |
      ↓         |
   Hono Route   |
      ↓         |
    Model       |
      ↓         |
   Response-----|
```

### [`systems/`](Systems)

Contains the various systems that operate on the simulation.

For now, these are mostly **pet systems**. Most of the logic responsible for the pets' behaviour and decision-making is located here.

### [`views/`](Views)

Contains the **Views** that can be communicated across the network.

Views are primarily used to flatten and manage the amount of data shared through network requests. Rather than exposing the complete internal state of a model, a View can provide only the information that needs to be communicated.

### [`app.tsx`](#app-tsx)

The main application entry point, which is run through `index.ts`.

It is responsible for starting the simulation and registering the application's routes.

### [`simulation.tsx`](#simulation-tsx)

The main simulation manager.

It initializes the simulation and manages the ticks that drive activities and pet behaviour.

The simulation is responsible for coordinating the progression of the world over time.
