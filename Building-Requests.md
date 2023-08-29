# Building Requests

First create a `Hexgate` instance.
```ts
import { auth, poll, Hexgate } from "hexgate"
import type { UnwrapResponse } from "hexgate"

const credentials = await poll(auth)
const hexgate = new Hexgate(credentials)
```

## Examples

### Get the current summoner

```ts
const getCurrentSummoner = hexgate
    .build('/lol-summoner/v1/current-summoner')
    .method('get')
    .create();

const mySummoner = (await getCurrentSummoner())
    .data satisfies UnwrapResponse<'GetLolSummonerV1CurrentSummoner'>;

console.log({ mySummoner });
```

### Check if a summoner name is available

```ts
const getNameIsAvailable = hexgate
  .build('/lol-summoner/v1/check-name-availability/{name}')
  .method('get')
  .create();

const nameIsAvailable = (await getNameIsAvailable({ name: `${mySummoner.displayName}` }))
  .data satisfies UnwrapResponse<'GetLolSummonerV1CheckNameAvailabilityNewSummonersByName'>;

console.log({ nameIsAvailable });
```