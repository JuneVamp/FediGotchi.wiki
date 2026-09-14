# Pet Systems

## [`src/systems/pet/petActivitySystem.ts`](Systems#srcsystemspetpetactivitysystemts)

**Purpose:** Tracks a pet's activity state, activity selection sources, current or reserved activity, and activity statistics.

### Class `petActivityStatistics`

**Description:** Aggregates a pet's activity counts and summary statistics.

#### Properties

- `activityCounts`: Number of times each activity ID has been recorded.
- `statistics`: Most recent, most common, and least common activity summary.
- `activityHistory20`: Reserved history collection for the pet's recent activities.

#### Methods

- `addNewActivity(activity, partner)`: Records an activity, updates counts, and recalculates summary statistics.

### Enum `petActivityState`

**Description:** Defines the lifecycle states used by a pet's activity system.

- `idle`: Pet is not currently seeking or doing an activity.
- `findingNewActivity`: Pet is selecting a new activity.
- `doingActivity`: Pet is currently performing an activity.
- `waitingForActivityResponse`: Pet is waiting for a partner response.
- `reservedForActivity`: Pet has reserved an activity slot.

### Class `petActivitySystem`

**Description:** Controls the pet's activity state machine and current/reserved activity references.

#### Properties

- `model`: Pet model controlled by this system.
- `knownPetxPetActivities`: Activities the pet can perform with another pet without an item.
- `state`: Current pet activity state.
- `currentActivity`: Activity currently being performed.
- `currentActivityPartner`: Partner for the current activity.
- `reservedActivity`: Activity awaiting a partner response.
- `reservedActivityPartner`: Partner associated with the reserved activity.
- `statistics`: Activity statistics tracker for the pet.

#### Methods

- `findingNewActivity()`: Changes the pet state to activity discovery.
- `onActivityTick(activityModel)`: Accepts a tick notification for an activity.
- `constructor(model)`: Initializes the system and loads known pet-to-pet activities.
- `getPossibleActivities()`: Combines environment-item activities with known pet-to-pet activities.
- `startActivity(activity, partner)`: Sets the pet to doing an activity.
- `awaitActivity(activity, partner)`: Reserves an activity while waiting for a partner response.
- `deleteAwaitingActivity()`: Requests deletion of the reserved remote activity.
- `awaitingActivityRejected()`: Clears the reservation and returns the pet to idle.
- `startAwaitingActivity()`: Promotes the reserved activity to the current activity.
- `onActivityFinished(activityFV)`: Clears current activity state and returns the pet to idle.
- `getCurrentActivity()`: Returns current activity and partner federation views, using empty views when unavailable.

## [`src/systems/pet/petCommunicationSystem.ts`](Systems#srcsystemspetpetcommunicationsystemts)

**Purpose:** Sends activity requests to remote pets and handles acceptance, rejection, unavailability, and timeout responses.

### Class `petCommunicationSystem`

**Description:** Communication coordinator for pet-to-pet activity requests.

#### Properties

- `model`: Pet model that owns this communication system.

#### Methods

- `constructor(model)`: Stores the owning pet model.
- `sendActivityRequest(activityFV, partner)`: Sends a request with a five-second timeout and updates the local activity state from the response.

## [`src/systems/pet/petConstants.ts`](Systems#srcsystemspetpetconstantsts)

**Purpose:** Stores configurable pet relationship decay, stat thresholds, and per-tick stat changes.

### Class `petConstants`

**Description:** Default behavior constants used by the pet simulation and decision systems.

#### Properties

- `ENTITY_RELATIONSHIP_DECAY_PER_TICK`: Entity relationship decay applied each simulation tick.
- `ACTIVITY_RELATIONSHIP_DECAY_PER_TICK`: Activity relationship decay applied each simulation tick.
- `BOREDOM_LOW_THRESHOLD`: Boredom value that can trigger a decision-system function.
- `SOLO_ACTIVITY_WILLINGNESS_THRESHOLD`: Random threshold used to decide whether a pet performs an activity alone.
- `STAT_THRESHOLDS`: Mapping from threshold function names to stat conditions.
- `PER_TICK_STAT_CHANGES`: Stat changes applied during each idle simulation tick.

## [`src/systems/pet/petDecisionSystem.ts`](Systems#srcsystemspetpetdecisionsystemts)

**Purpose:** Chooses pet activities and partners, responds to incoming activity requests, and triggers behavior from stat thresholds.

### Class `petDecisionSystem`

**Description:** Pet behavior and activity-selection coordinator.

#### Properties

- `model`: Pet model controlled by the decision system.

#### Methods

- `constructor(model)`: Stores the owning pet model.
- `onPartnerAcceptedActivity()`: Hook for decision updates after a partner accepts an activity.
- `onPartnerRejectedActivity()`: Hook for decision updates after a partner rejects an activity.
- `updatePetRelationship()`: Placeholder for relationship updates after interaction.
- `didPetLikeActivity()`: Placeholder for evaluating activity enjoyment.
- `respondToActivityRequest(activityModel, partner)`: Accepts or rejects an incoming request based on willingness.
- `pickActivityFromList(activities, partner)`: Selects an activity using willingness as the random weight.
- `willingToDoActivity(activity)`: Returns the pet's current willingness score for an activity.
- `wantToDoActivitySolo(activity)`: Uses the configured random threshold to decide whether to act alone.
- `pickPartnerForActivity(partnerList, activity)`: Selects a partner using partner willingness as the random weight.
- `willingnessToPickPartner(partner)`: Returns the pet's current willingness score for a partner.
- `tryToDoActivity()`: Finds an activity, optionally selects a partner, creates the remote activity, and starts or requests participation.
- `triggerStatThresholdBasedFunction(functionName)`: Invokes a decision method whose name matches a configured stat threshold.
- `bored_start_activity(petDecisionSystem)`: Starts activity discovery when the pet is idle and bored.

## [`src/systems/pet/petRelationshipSystem.ts`](Systems#srcsystemspetpetrelationshipsystemts)

**Purpose:** Stores relationship values associated with activities and remote entities.

### Class `petRelationshipSystem`

**Description:** Relationship state holder for one pet.

#### Properties

- `model`: Pet model that owns the relationship system.
- `activityRelationshipDict`: Relationship values keyed by activity name.
- `entityRelationshipDict`: Relationship values keyed by entity unique ID.

#### Methods

- `constructor(model)`: Stores the owning pet model.

## [`src/systems/pet/petSimulationSystem.ts`](Systems#srcsystemspetpetsimulationsystemts)

**Purpose:** Advances pet statistics, applies activity effects, decays relationships, and evaluates stat thresholds.

### Class `petSimulationSystem`

**Description:** Per-tick simulation engine for pet stats and behavior triggers.

#### Properties

- `model`: Pet model controlled by the simulation system.
- `tickCount`: Number of idle simulation ticks processed.
- `stats`: Current boredom, hunger, energy, and happiness values.

#### Methods

- `constructor(model)`: Stores the owning pet model.
- `tick()`: Increments the tick count and applies per-tick changes.
- `perTickStatChanges()`: Applies configured stat changes and decays activity/entity relationships.
- `processStatChanges(statChanges)`: Applies, clamps, and threshold-checks stat changes.
- `isActivityFeasable()`: Placeholder for activity feasibility checks.
