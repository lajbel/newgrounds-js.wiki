# Functions

## init
Connect your game with Newgrounds.js

```js 
init(appID: string, cipher: string, config: object) 
```

### Example

```js
import { init } from "newgrounds";

init("521024:EFSANEL", "flsa9qlence/==", { 
    debug: true, // use debugs mode - default false 
});
```

## unlockMedal
Unlock a medal