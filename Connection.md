# Connection

[`Connection`](./src/modules/connection/index.ts) is an abstraction on top of `Hexgate` & `LcuClient`. It quietly handles authentication and connection with the Lcu.

### onStatusChange

```ts
import { Connection } from 'hexgate'

const client = new Connect({
  onStatusChange(status, prev) {
    client.logger.info({ status }, 'client status changed')
  } 
})

client.connect()
```

### onConnect

Once the websocket is ready, `onConnect` is called with your **`SafeConnection<Logger, Recipe>`** guaranteeing **`NonNullable`** access to `https`, `ws`, & `recipe`.

```ts
new Connection({
  async onConnect(con) {
    con.ws.subscribe('OnJsonApiEvent_lol-champ-select_v1_session', handleChampSelect)
    con.logger.info("Connected to the lcu!")
  }
}).connect()
```

### onDisconnect

When the websocket is closed, `onDisconnect` is called with your **`UnsafeConnection<Logger, Recipe>`**, guaranteeing **`null`** access to `https`, `ws`, & `recipe`.

The default behavior is to do nothing when the League of Legends client shuts down.

```ts
new Connection({
  async onDisconnect(discon) {
    // Wait for LoL to restart
    await sleep(4000)
    // Reconnect
    discon.connect()
  }
}).connect()
```