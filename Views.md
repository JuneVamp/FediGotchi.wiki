# Views

Views are primarily used to flatten and manage the amount of data shared through network requests. Rather than exposing the complete internal state of a model, a View can provide only the information that needs to be communicated.

These are especially important when communicating using the [API endpoints](Routes#formats), as they control what data is sent and received while keeping the model as complex as needed.

## [`src/views/activityView.ts`](Views#srcviewsactivityviewts)


### Interface `ActivityView`

- `name`: Activity name.
- `FV`: Optional federation view.
- `entityLimit`: Allowed min and max number of participant.
- `statAffected`: Stats changed by the activity per tick.
- `maxTicks`: Number of ticks after which the [activity finishes](Models#class-activitymodel).
- `item`: Optional [ItemView](Views#interface-itemview) associated with the activity.
- `entitiesInvolved`: Optional participant [FederationView](Network#class-federationview)s.
- `status`: Activity lifecycle state.
- `progress`: Completed activity ticks.

## [`src/views/environmentView.ts`](Views#srcviewsenvironmentviewts)


### Interface `EnvironmentView`

- `name`: Environment name.
- `imageSrc`: Optional environment image path.
- `items`: Names of items available in the environment.
- `FV`: [EnvironmentFV](Network#class-environmentfv).
- `petsFV`: [PetFV](Network#class-petfv) references in the environment.

## [`src/views/itemView.ts`](Views#srcviewsitemviewts)


### Interface `ItemView`

- `name`: Item name.
- `imageSrc`: Optional item image path.
- `available`: Whether the item can currently be used.
- `numUsers`: Supported user count range.
- `activityName`: Optional activity enabled by the item.

## [`src/views/petView.ts`](Views#srcviewspetviewts)


### Interface `PetView`

- `name`: Pet name.
- `FV`: [PetFV](Network#class-petfv).
- `imageSrc`: Pet image path.
- `entityRelationships`: Relationship values for pets and users.
- `activityRelationships`: Relationship values for activities.
- `stats`: Current pet statistics.
- `environmentFV`: [EnvironmentFV](Network#class-environmentfv).
- `activity`: Current activity and partner federation views.
- `activityStatistics`: Aggregated pet activity statistics.
