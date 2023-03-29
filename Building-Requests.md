# TO BE WRITTEN


```ts
import { auth, poll, Hexgate } from "hexgate"
import type { UnwrapResponse } from "hexgate"

const credentials = await poll(auth)
const hexgate = new Hexgate(credentials)

/// Get the current summoner
const getCurrentSummoner = hexgate
    .build('/lol-summoner/v1/current-summoner')
    .method('get')
    .create();

const mySummoner = (await getCurrentSummoner())
    .data satisfies UnwrapResponse<'GetLolSummonerV1CurrentSummoner'>;

/// Check if a summoner name is available
const getNameIsAvailable = hexgate
  .build('/lol-summoner/v1/check-name-availability/{name}')
  .method('get')
  .create();

const nameIsAvailable = (await getNameIsAvailable({ name: `${mySummoner.displayName}` }))
  .data satisfies UnwrapResponse<'GetLolSummonerV1CheckNameAvailabilityNewSummonersByName'>;

/// OUTPUT
console.log({ mySummoner, nameIsAvailable });
```