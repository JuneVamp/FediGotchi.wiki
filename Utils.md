## `src/utils.ts`

**Purpose:** Provides random-selection, string, file-output, and JSON-response helpers.

### Functions

- `weighted_random(options)`: Selects an item from weighted options using cumulative probability.
- `getRandomInt(min, max)`: Returns a random integer with an inclusive minimum and exclusive maximum.
- `getRandomIntInclusive(min, max)`: Returns a random integer with inclusive minimum and maximum.
- `capitalizeFirstLetter(val)`: Lowercases a string and capitalizes its first character.
- `writeToCsvFile(filePath, data)`: Creates the parent directory if needed and appends data to a CSV file.
- `writeToJsonFile(filePath, data)`: Creates the parent directory if needed and writes formatted JSON to a file.
- `getJson(response)`: Validates an HTTP response, parses JSON, and returns `null` on failure.