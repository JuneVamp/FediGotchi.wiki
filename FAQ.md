# Frequently Asked Questions

## What starts the application?

`app.tsx` creates the Hono application.

It registers the routes.

It creates `Simulation`.

It starts the simulation ticker.

See [How It All Works](How-does-it-all-work#what-happens-when-the-server-starts).

## What is the `Simulation` class?

`Simulation` manages one server's world.

It stores pets, environments, and activities.

It also starts the timer that advances the world.

See [Simulation](Simulation).

## What is a model?

A model stores the real state of an object.

For example, `PetModel` stores one pet.

`EnvironmentModel` stores one environment.

`ActivityModel` stores one activity.

See [Models](Models).

## What is a system?

A system controls one part of a pet's behavior.

For example, `petDecisionSystem` chooses activities.

`petSimulationSystem` changes stats over time.

See [Pet Systems](Systems).

## What is a federation view?

A federation view is a reference to an object on a server.

It stores the object's ID and server URL.

It uses HTTP requests to communicate with that object.

See [Network Federation Views](Network).

## How do two servers communicate?

A federation view sends an HTTP request.

A route receives the request.

The route finds the correct model.

The model handles the request.

The route returns JSON.

See [How an API Request Moves Through the Server](How-does-it-all-work#how-an-api-request-moves-through-the-server).

## How does a pet choose an activity?

`petDecisionSystem` asks `PetModel` for possible activities.

`PetModel` asks `petActivitySystem` for the activities.

The decision system chooses an activity based on the pet's willingness.

It may also choose a partner.

See [How a Pet Chooses an Activity](How-does-it-all-work#how-a-pet-chooses-an-activity).

## What happens during an activity?

`ActivityModel.tick()` increases the activity progress.

It sends progress to the participating pets.

When progress reaches `maxTicks`, the activity finishes.

The pets then return to the `idle` state.

See [How an Activity Sends Progress](How-does-it-all-work#how-an-activity-sends-progress).

## Where can I find the API endpoints?

The API endpoints are documented on the [Routes](Routes) page.

## Where can I find the data definitions?

The static activities, items, and environments are documented on the [Data](Data) page.
