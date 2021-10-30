# init
Connect your game with Newgrounds.js

```ts 
init(appID: string, cipher: string, config: object) 
```

**Example**

```js
import { init } from "newgrounds";

init("521024:EFSANEL", "flsa9qlence/==", { 
    debug: true, // use debugs mode - default false 
});
```

# unlockMedal
Unlock a medal

```ts
unlockMedal(id: number);
```

**Example**
```js
unlockMedal(251921);
```
# postScore
Post a score in a scoreboard

```ts
postScore(id: number, score: number);
```

**Example**

```js
postScore(52102, 1) // scoreboard id and score for post 
```