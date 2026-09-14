# Network Federation Views

Federation views are like contacts, these are wrapper class that acts like a reference to the associated model. 

Each federation view inherits from [federationView](#class-federationview) and thus has all the corrosponding fields.

Federation Views of a model calls the corrsponding [API route](Routes#routes) it makes access to those endpoints much easier allowing you to call a function instead of making fetch requests to the API.

## [`src/network/federationView.ts`](Network#srcnetworkfederationviewts)

**Purpose:** Base class that every federation view class inherits from, provides common way to access requests and checks them for validity.

### Class `FederationView`

**Description:** Base remote-entity reference containing an ID, server URL, unique ID, type, and API request helpers.

#### Properties

- `id`: Entity ID on its owning server.
- `serverURL`: Base URL of the owning server.
- `uniqueID`: Combined entity ID and server identifier.
- `type`: Entity type such as pet, environment, activity, or user.

#### Methods

- `constructor(id, serverURL, type)`: Initializes the remote entity reference and derived unique ID.
- `createUniqueID(id, serverURL)`: Combines an ID and normalized server URL into a unique identifier.
- `parseUniqueID(uniqueID)`: Splits a unique identifier into its ID and server URL components, may not always work.
- `postRequest(endpoint, body)`: Sends a JSON POST request to the remote server API and validates the [response shape](Routes#formats).
- `getRequest(endpoint)`: Sends a GET request to the remote server API and validates the [response shape](Routes#formats).

## [`src/network/activityFV.ts`](Network#srcnetworkactivityfvts)

**Purpose:** Implements remote activity operations through the federation API.

### Class `ActivityFV`

**Description:** Federation view for remotely hosted activities.

#### Properties

- `name`: Activity name used when creating the remote activity.

#### Methods

- `constructor(id, serverURL, name)`: Creates an activity federation view.
- `create()`: Creates the activity on the remote server. [MUST be called before any other functions.](Routes#endpoints-2)
- `addPet(petFV)`: Adds a [PetFV](Network#class-petfv) participant to the remote activity.
- `addUser(userFV)`: Adds a [UserFV](Network#class-userfv) participant to the remote activity.
- `start()`: Starts the remote activity.
- `delete()`: Deletes the remote activity.
- `getView()`: Retrieves the remote [activity view](Views#interface-activityview).
- `getModel()`: Retrieves a remote activity's view and reconstructs an [ActivityModel](Models#class-activitymodel).

## [`src/network/environmentFV.ts`](Network#srcnetworkenvironmentfvts)

**Purpose:** Implements remote environment queries and membership operations.

### Class `EnvironmentFV`

**Description:** Federation view for remotely hosted environments.

#### Methods

- `constructor(id, serverURL)`: Creates an environment federation view.
- `getView()`: Retrieves the remote environment view.
- `getPets()`: Retrieves and maps remote [PetFV](Network#class-petfv) references in the environment.
- `getItems()`: Retrieves and maps remote item views into item models.
- `addPet(petFV)`: Adds a [PetFV](Network#class-petfv) to the remote environment.
- `removePet(petFV)`: Removes a [PetFV](Network#class-petfv) from the remote environment.

## [`src/network/petFV.ts`](Network#srcnetworkpetfvts)

**Purpose:** Implements remote pet queries and activity/environment communication.

### Class `PetFV`

**Description:** Federation view for remotely hosted pets.

#### Methods

- `constructor(id, serverURL)`: Creates a pet federation view.
- `getView()`: Retrieves the remote [pet view](Views#interface-petview).
- `setEnvironment(environmentFV)`: Requests that the remote pet change environments.
- `activityRequest(activityFV, partnerFV)`: Sends an activity request to the remote pet.
- `activityTick(activityFV)`: Sends an activity progress tick to the remote pet.
- `activityFinished(activityFV)`: Notifies the remote pet that an activity finished.

## [`src/network/userFV.ts`](Network#srcnetworkuserfvts)

**Purpose:** Represents users as remote federation participants in activities.

### Class `UserFV`

**Description:** Federation view for users participating in federated activities.

#### Methods

- `constructor(id, serverURL)`: Creates a user federation view.
- `activityTick(activityFV)`: Placeholder for notifying a user about an activity tick.
- `activityFinished(activityFV)`: Placeholder for notifying a user that an activity finished.
