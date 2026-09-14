# How It All Works

This page explains how FediGotchi works from start to finish.

## Contents
- [The Main Parts](#the-main-parts)
- [What Happens When the Server Starts](#what-happens-when-the-server-starts)
- [What Happens On Each Simulation Tick](#what-happens-on-each-simulation-tick)
- [How a Pet Starts an Activity](#how-does-pet-start-activity)
- [How a Pet Chooses an Activity](#how-a-pet-chooses-an-activity)
- [How a Partner Activity Works](#how-a-partner-activity-works)
- [How a Solo Activity Works](#how-a-solo-activity-works)
- [How an Activity Sends Progress](#how-an-activity-sends-progress)
- [How an API Request Moves Through the Server](#how-an-api-request-moves-through-the-server)



The short version is:

```text
app.tsx
	-> Simulation
		-> Models
			-> Pet systems
				-> Federation views
					-> API routes
						-> Models on this or another server
```

The application has two jobs:

1. Keep the world in memory.
2. Let pets and servers communicate with each other.

## The Main Parts

### `app.tsx`

`app.tsx` creates the Hono application.

It registers the API routes.

It creates the main [Simulation](Simulation) object.

It starts the simulation ticker.

It also serves files from the `public` directory.

See [Application](app) for details.

### `Simulation`

`Simulation` is the manager for one server.

It stores maps of:

- `PetModel` objects.
- `EnvironmentModel` objects.
- `ActivityModel` objects.

See [Simulation](Simulation) and [simulation tick explained](#what-happens-on-each-simulation-tick) for more details.

### Systems

Systems decide what a pet does.

The systems belong to a `PetModel`.

- `petSimulationSystem` changes pet stats over time.
- `petDecisionSystem` chooses activities and partners.
- `petActivitySystem` tracks the current activity state.
- `petCommunicationSystem` sends activity requests.
- `petRelationshipSystem` stores relationship values.
- `petConstants` stores thresholds and per-tick values.

See [Pet Systems](Systems).

### Federation views

- A federation view is a reference to an object on a server.
- It does not contain the complete object.
- It contains the object's ID and server URL.
    For example, `PetFV` refers to a pet.
    The view sends HTTP requests when it needs to use that pet.

See [Network Federation Views](Network).

### Routes

- Routes receive HTTP requests.
- They find the correct model in a map.
- They call a method on that model.
- They return a small JSON response.
- Routes are the entry point for communication between servers.

See [Routes](Routes).

## What Happens When the Server Starts

1. `app.tsx` creates the application
2. `app.tsx` creates `Simulation`
3. `Simulation` creates environments
4. `Simulation` creates pets
5. `Simulation` starts the ticker

Each pet is a [PetModel](Models#class-petmodel) and creates its own [pet systems](Systems).

The pet receives an `EnvironmentFV` for its environment. The pet uses this environment's server URL when it creates its own federation views. See [EnvironmentModel](Models#class-environmentmodel).

The environment stores a `PetFV` for the pet.
This creates the connection:

```text
Simulation
	-> PetModel
		-> EnvironmentFV
			-> EnvironmentModel
				-> PetFV
					-> PetModel
```

>[!NOTE]
> The two models are connected through [federation views](Network).



## What Happens On Each Simulation Tick

`Simulation` calls `PetModel.tick()` for pets 
that are not doing an activity.

`PetModel.tick()` calls `petSimulationSystem.tick()`.

`petSimulationSystem` then changes the pet's stats and Checks stat thresholds in [pet constants](Systems#class-petconstants).

Activities are also ticked.

`ActivityModel.tick()` increases the activity progress and sends progress to every participant through a [federation view](Network#class-petfv). The participants are stored in [ActivityModel](Models#class-activitymodel).

When the activity reaches `maxTicks`, `ActivityModel.finished()` runs.
The activity then calls its completion callbacks (which includes notifying the pet and users involved that activity is completed)

## How does pet start activity
After a tick happens, the pet checks if a threshold is reached. The [pet decision system](Systems#class-petdecisionsystem) is then asked to call the corresponding activity.

For example, a pet with low boredom can trigger `bored_start_activity()`. The thresholds are stored in [pet constants](Systems#class-petconstants).


## How a Pet Chooses an Activity

The choice starts in `petDecisionSystem`.

1. The decision system looks for activities

    `petDecisionSystem.tryToDoActivity()` is called. 

    It asks `PetModel.getPossibleActivities()` for possible activities.

    `PetModel` asks `petActivitySystem.getPossibleActivities()`.

    The activity system combines:
    - Activities enabled by items in the current environment.
    - Activities that pets can do together without an item.

2. The decision system chooses an activity

    `petDecisionSystem.pickActivityFromList()` chooses an activity.

3. The decision system chooses a partner

    Some activities are solo activities.

    Some activities need another pet.

    For a partner activity, `pickPartnerForActivity()` chooses a pet.

4. The pet starts or requests the activity

    `PetModel.startActivity()` handles the local start.

    `PetModel.sendActivityRequest()` handles a partner request.

    `petCommunicationSystem.sendActivityRequest()` sends the request through the partner's `PetFV`.

## How a Solo Activity Works

The flow is:

```text
petDecisionSystem
	-> PetModel
		-> ActivityModel
			-> ActivityFV
				-> Activity route
```

The steps are:

1. `petDecisionSystem` chooses a solo activity.
2. `PetModel` creates the activity.
3. `ActivityModel.createFV()` creates the activity reference.
4. `ActivityFV.create()` creates the activity on the owning server (the server containing the item associated to activity or the pet's own server).
5. `ActivityFV.addPet()` adds the pet as a participant.
6. `ActivityFV.start()` starts the activity.
7. The simulation ticker calls `ActivityModel.tick()`.
8. The activity applies its stat changes.
9. The activity finishes at `maxTicks`.
10. `PetModel.activityFinished()` clears the pet's activity state.

The activity route is responsible for creating, starting, and deleting the activity model.

## How a Partner Activity Works

The partner can be on the same server or on another server.

The flow is:

```text
Pet A
	-> Pet A's petCommunicationSystem
		-> Pet B's PetFV
			-> Server B's pet route
				-> Pet B's PetModel
					-> Pet B's petDecisionSystem
```

The steps are:

1. Pet A chooses an activity that needs a partner.
2. Pet A creates an `ActivityModel`.
3. Pet A creates an `ActivityFV` for that activity.
4. Pet A reserves the activity while waiting.
5. `petCommunicationSystem` sends an activity request to Pet B.
6. `PetFV.activityRequest()` sends the HTTP request.
7. The pet route finds Pet B's `PetModel`.
8. The route calls `PetModel.recieveActivityRequest()`.
9. Pet B's `petDecisionSystem` accepts or rejects the request.
10. The response travels back to Pet A.

If Pet B accepts, Pet A starts the reserved activity.

If Pet B rejects, Pet A deletes the waiting activity.

If Pet B does not answer in time, Pet A also clears the waiting activity.

## How an Activity Sends Progress

The `ActivityModel` owns the activity progress.

Each activity tick does this:

1. `ActivityModel.tick()` increases `progress`.
2. The activity sends a tick to each participant.
3. A local participant receives the tick directly.
4. A remote participant receives the tick through `PetFV.activityTick()`.
5. The pet route calls `PetModel.processActivityTick()`.
6. The pet applies the activity's stat changes.

When the activity finishes:

1. `ActivityModel.finished()` changes the status to `finished`.
2. It runs the completion callbacks.
3. Remote participants receive `PetFV.activityFinished()`.
4. The pet route calls `PetModel.activityFinished()`.
5. `petActivitySystem` returns the pet to the `idle` state.

## How an API Request Moves Through the Server

Every request follows the same basic path:

```text
Federation view
	-> HTTP request
		-> Hono route
			-> route middleware
				-> model method
					-> JSON response
```

For example, to get a pet:

1. Code calls `PetFV.getView()`.
2. `FederationView.getRequest()` sends a GET request.
3. The pet route receives the request.
4. `petMiddleWare()` finds the pet by its ID.
5. The route calls `PetModel.getView()`.
6. `PetModel` returns a `PetView`.
7. The route sends the view as JSON.
8. `PetFV` validates the response and returns the data.

The server sends views instead of sending complete models keeping private or internal model state inside the server.

See [Views](Views).

For common questions, see the [FAQ](FAQ).