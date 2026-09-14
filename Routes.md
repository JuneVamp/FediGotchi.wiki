# Routes
**Purpose:** Defines API endpoints and what to do when the endpoint is reached. This is the only way any communication happens ; both within the server and communciation to other servers follow the same 'route'.

Each route has a corresponding function in the relevant [Federation View](Network#class-federationview) for that model.

## Formats
Each route will always return in json format of 
```json
{
accepted : Boolean,
message : String,
otherFields: Any
}
```
Please check the corrosponding routes as they have the fields returned and required documented before each endpoint in the format of 
```
(requiredFields) -> (returnedFields)
```

## Registering routes
These routes are registered in [`app.tsx`](Home#app-tsx) with a prefix.
Meaning each endpoint will respond to the prefix + the endpoint. eg:

For the endpoint `/:petID/set-environment` \
and prefix `/api/pets` \
the endpoint becomes `/api/pets/:petID/set-environment`  

## `src/routes/petRoutes.ts`
Registered under prefix `/api/pets` in [`app.tsx`](Home#app-tsx).

**Purpose:** API endpoints for listing pets, retrieving pet views, changing environments, and processing activity communication.

### Functions and Local Declarations

- `createPetRoutes(pets)`: Builds a Hono router backed by a map of [PetModel](Models#class-petmodel) instances.
- `AppEnv`: Hono context type containing the current `PetModel`.
- `router`: Hono router for pet endpoints.
- `petMiddleWare(c, next)`: Loads a pet by route ID and stores it in the request context.

### Endpoints

- GET `/`: Returns [PetView](Views#interface-petview) for all pets.
- GET `/:petID`: Returns one pet's [PetView](Views#interface-petview).
- POST `/:petID/set-environment`: Changes a pet's [environment federation view](Network#class-environmentfv).
- POST `/:petID/activity-request`: Delivers an activity request to the pet, returns with the pet's response.
- POST `/:petID/activity-tick`: Delivers one tick of a pet's activity. Sent by an [ActivityModel](Models#class-activitymodel).
- POST `/:petID/activity-finished`: Tells a pet that its activity has finished. Sent by an [ActivityModel](Models#class-activitymodel).

## `src/routes/environmentRoutes.ts`
Registered under prefix `/api/environments` in [`app.tsx`](Home#app-tsx).

**Purpose:** Defines API endpoints for environment views, pets, and environment items.

### Functions and Local Declarations

- `createEnvironmentRoutes(environments)`: Builds a Hono router backed by an environment map.
- `AppEnv`: Hono context type containing the current `EnvironmentModel`.
- `router`: Hono router for environment endpoints.
- `environmentMiddleware(c, next)`: Loads an environment by route ID and stores it in the request context.

### Endpoints

- GET `/`: Returns [EnvironmentView](Views#interface-environmentview) for all environments.
- GET `/:environmentID`: Returns one environment's [EnvironmentView](Views#interface-environmentview).
- POST `/:environmentID/add-pet`: Adds a [PetFV](Network#class-petfv) to an environment.
- POST `/:environmentID/remove-pet`: Removes a [PetFV](Network#class-petfv) from an environment.
- GET `/:environmentID/pets`: Returns all [PetFV](Network#class-petfv) references in an environment.
- GET `/:environmentID/items`: Returns all [ItemView](Views#interface-itemview)s in an environment.

## `src/routes/activityRoutes.ts`

**Purpose:** Defines API endpoints for creating, reading, updating participants, starting, and deleting activities.

### Functions and Local Declarations

- `createActivityRoutes(activities)`: Builds a Hono router backed by an activity map.
- `AppEnv`: Hono context type containing the current `ActivityModel`.
- `router`: Hono router for activity endpoints.
- `activityMiddleware(c, next)`: Loads an activity by route ID and stores it in the request context.


### Endpoints

- GET  `/`: Returns the activity listing response and active activity views.
- GET  `/:activityID`: Returns one activity's view.
- POST `/:activityID/create`: Creates an activity from static activity data and a supplied federation view.
- POST `/:activityID/delete`: Removes an activity from the activity map.
- POST `/:activityID/add-pet`: Adds a pet participant.
- POST `/:activityID/add-user`: Adds a user participant.
- POST `/:activityID/start`: Starts an activity and registers cleanup after completion.

> [!WARNING]
> An activity MUST be created before it can return views, start or tick.
> The /:activityID before /create is the ID of the activity that is being created. 
> This route is the only route that doesn't check if the activity exists (check the middleware)

## `src/routes/miscRoutes.ts`

**Purpose:** Reserved for miscellaneous API endpoints.


## `src/routes/userRoutes.ts`

**Purpose:** Reserved for user-related API endpoints.
