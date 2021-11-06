# connect
Connect your game with Newgrounds.js

```ts 
connect(appID: string, cipher: string, config: object) 
```

**Example**

```js
import { connect } from "newgrounds.js";

connect("521024:EFSANEL", "flsa9qlence/==", { 
    debug: true, // use debugs mode - default false 
});
```

# unlockMedal
Unlock a medal. <[Source](https://www.newgrounds.io/help//components/#medal-unlock)>

```ts
unlockMedal(id: number);
```

**Example**
```js
import { unlockMedal } from "newgrounds.js";

unlockMedal(251921);
```
# postScore
Post a score in a scoreboard. <[Source](https://www.newgrounds.io/help//components/#scoreboard-postscore)>

```ts
postScore(id: number, score: number);
```

**Example**

```js
import { postScore } from "newgrounds.js";

postScore(52102, 1) // scoreboard id and score for post 
```

# getScores
Get scores data from a Scoreboard. <[Source](https://www.newgrounds.io/help//components/#scoreboard-getscores)>

```ts
getScores(id: number, user: number | string, period: string, social: boolean, skip: number, limit: number);
```

**Example**
```js
import { getScores } from "newgrounds.js";

getScores(281942, 0, "A", false, 0, 20);
```