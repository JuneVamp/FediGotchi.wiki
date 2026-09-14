# Models

## Class `ActivityModel`
Source : `src/models/activityModel.ts`


### Properties

- `name`: Human-readable activity name 
> unlike the pet and environment, activity id is not human readable and isn't same as the activity name.
- `FV`: Optional [ActivityFV](Network#class-activityfv) representing this activity on a server.
- `statAffected`: Stat changes applied by the activity.
- `maxTicks`: Number of ticks required to finish the activity.
- `entityLimit`: Minimum and maximum number of participants allowed.
- `item`: Optional item that enables the activity.
- `entitiesInvolved`: Federation views for [pets](Network#class-petfv) and [users](Network#class-userfv) participating in the activity.
- `status`: Activity lifecycle state: `waiting`, `active`, or `finished`.
- `progress`: Number of activity ticks completed.
- `finishedCallbacks`: List of functions invoked when the activity finishes.
- `timeoutHandle`: Timeout used to finish an activity that never starts.

### Methods

- `constructor(name, statAffected, maxTicks, entityLimit)`: Initializes the activity.
- `fromStringData(activityString)`: Builds an activity from the matching entry in [`data.json`](Data#srcdatadatajson).
- `fromFV(activityFV)`: Retrieves an [activity view](Views#interface-activityview) from a remote server and reconstructs an [activity model](Models#class-activitymodel).
- `partnerRequirement()`: Returns whether the activity requires or can have a partner.
- `createFV(creator, serverURL)`: Creates and stores a federation view with a unique activity ID.
> [!TIP]
> Use this to create the activity id

- `start()`: Changes a waiting activity to the active state.
- `addUser(userFV)`: Adds a user participant and registers its completion callback.
- `addPet(petFV)`: Adds a pet participant and registers its completion callback ([calls activity finished on the FV](Network#class-petfv))
- `tick()`: Advances active activity progress and notifies each participant ([calls activity finished on the FV](Network#class-userfv)).
- `finished()`: Marks the activity finished and invokes all completion callbacks.
- `getView()`: Produces the serializable [ActivityView](Views#interface-activityview) representation.



## Class `EnvironmentModel`
Source : `src/models/environmentModel.ts`

### Properties

- `name`: Environment name and local map key.
- `FV`: the [federation view](Network#class-environmentfv) for this environment.
- `items`: Items available in the environment.
- `petsFV`: [Federation views for pets](Network#class-petfv) currently in the environment.
- `imageSrc`: Optional environment background image path.

### Methods

- `constructor(name, serverURL, items, imageSrc)`: Initializes the environment and creates its federation view.
> Since environments are tied to a server, giving them a serverURL allows to create a FV and then propogate the serverURL to pets on this server and environment.
- `getView()`: Produces the serializable [EnvironmentView](Views#interface-environmentview).
- `fromStringData(name, serverURL)`: Builds an environment and its items from [`data.json`](Data#srcdatadatajson).
- `getAllPetsFV()`: Returns all [pet federation view](Network#class-petfv)s registered in the environment.
- `removePet(petFV)`: Removes a matching [pet federation view](Network#class-petfv) from the environment.
- `addPet(petFV)`: Adds a [pet federation view](Network#class-petfv) to this environment. 



## Class `ItemModel`
Source: `src/models/itemModel.ts`

### Properties

- `name`: Item name.
- `available`: Whether the item is currently available for use (Doesn't do anythign right now).
- `numUsers`: Minimum and maximum number of users supported by the item. (again does nothing rn.)
- `activityName`: Optional activity name associated with the item.

### Methods

- `constructor(name, activityName)`: Initializes an item.
- `fromStringData(itemName)`: Builds an item from the matching [`data.json`](Data#srcdatadatajson) entry.
- `getActivity()`: Creates an [activity model](#class-activitymodel) from the if the activity name matches [`data.json`](Data#srcdatadatajson) 
- `getView()`: Produces the serializable [ItemView](Views#interface-itemview) representation.


## Class `PetModel`
Source: `src/models/petModel.ts`

Represents a pet and coordinates its activity, communication, simulation, decision, and relationship systems.

### Properties

- `name`: Pet name and local map key.
- `imageSrc`: Optional pet image path.
- `environmentFV`: [EnvironmentFV](Network#class-environmentfv) for the pet's current environment.
- `FV`: [Federation view](Network#class-petfv) for the this pet.
- `activitySystem`: Manages the pet's activity state and current activity in the [pet activity system](Systems#class-petactivitysystem).
- `communicationSystem`: Sends activity requests to remote partners through the [pet communication system](Systems#class-petcommunicationsystem).
- `simulationSystem`: Updates stats and relationships over time through the [pet simulation system](Systems#class-petsimulationsystem).
- `decisionSystem`: Chooses activities to do, when to do them and responds to activity requests through the [pet decision system](Systems#class-petdecisionsystem).
- `relationshipSystem`: Stores activity and entity relationship values through the [pet relationship system](Systems#class-petrelationshipsystem).
- `petConstants`: stores thresholds, decay rates, and per-tick changes, and any other constants that can be different for each pet through the [pet constants](Systems#class-petconstants)

### Methods

- `constructor(name, environmentFV, imageSrc)`: Initializes the pet identity, environment, image, and behavior systems.
- `getView()`: Produces the complete serializable [PetView](Views#interface-petview).
- `setEnvironment(environmentFV)`: Updates the pet's [environment federation view](Network#class-environmentfv).
- `tick()`: Advances the simulation system when the pet is not doing an activity.
- `getPossibleActivities()`: Retrieves activities available from the pet's environment and known activities.
- `startActivity(activity, partner)`: Starts an activity, optionally with a partner.
- `deleteActivity(activity)`: Requests deletion of an activity from its remote server.
- `sendActivityRequest(activity, partner)`: Reserves an activity and requests participation from another pet.
- `deleteAwaitingActivity()`: Deletes the activity currently awaiting a partner response.
- `recieveActivityRequest(activityFV, partnerFV)`: Retrieves a requested activity and asks the [decision system](Systems#class-petdecisionsystem) whether to accept it.
- `activityAccepted()`: Starts the reserved activity after a partner accepts.
- `activityRejected()`: Clears the reserved activity after a partner rejects it.
- `activityPartnerNotAvailable()`: Clears the reserved activity when the partner cannot participate.
- `activityFinished(activityFV)`: Handles completion of an activity and returns the result.
- `processActivityTick(activityFV)`: receives and applies a [remote activity](Network#class-activityfv) tick and its stat changes.
- `getStats()`: Returns the pet's current simulation statistics.
- `getCurrentActivity()`: Returns the current activity and partner federation views.
- `getActivityRealtionships()`: Returns activity relationship values.
- `getEntityRelationships()`: Returns entity relationship values.
- `updateRelationshipWithEntity(entityUniqueID, newValue)`: Updates one entity relationship value. 
- `updateRelationshipWithActivity(activityName, newValue)`: Updates one activity relationship value.
- `tryToCallDecisionSystemFunction(functionName)`: Invokes a named [decision system](Systems#class-petdecisionsystem) threshold function. check 