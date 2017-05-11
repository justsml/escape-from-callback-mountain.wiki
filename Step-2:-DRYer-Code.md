## Detailed Steps

### Required Tasks

1. Promisify Dependencies w/ `Bluebird.promisify`, `Bluebird.promisifyAll`, or `denodify`.
1. Replace all occurrences of `callback(...)` with either a `return Promise.reject(err)` for errors, or anything else for success (Promises and values are handled the same).
1. Ensure every function uses `return` at least once.
1. Remember you can start a Promise-chain with literals or variables using `Promise.resolve(user)`.
1. If you don't have a 'starting' value/parameter you can always `.resolve()` w/o params. Like so: `() => Promise.resolve().then(lookupGps)` - though you could probably `() => lookupGps`.

This may look like a lot of change for a single PR, however all these steps are required before your code will likely run.

The first few times you go through this process it'll seem fraught with peril. With a bit of practice, it actually becomes a very speedy process. I used to take 3+ hours converting a 500-line file. Now the same size task takes about 15-30 minutes. _See Common Issues section below._


### Recommended Tasks - Code Clarity

1. Use destructuring to define function params. This makes it easier to understand exactly what a function needs, which should make it's purpose clear (assuming a reasonable name). 
1. Conversely, finding the `return`s in the function should let you quickly reason about the code-execution-path.
1. The previous 2 steps have a way of forcing you to write single-purpose functions. 

### Common Issues

This approach can be maddening at first - I often used to run into 2 issues: no visibility into errors and forgetting to `return`. It turns out they are potentially related issues.

* Using Bluebird solves many wrong/incorrect stacktrace issues.
* These issues: 'silent exit with or w/o error' or 'empty return value' or hanging `.then()` have 2-3 general causes:
  * 95% of the time: Failed to `return` from function.
  * 4% of the time it's a complicated hierarchy - say +3 Promise chains deep. This will resemble `callback hell`. Don't do this - either break apart the 3 Promise chains, or flatten it out into 1 promise declaration. A good Promise nesting rule-of-thumb: only create a new Promise 'chain' when inside a [collection method](http://bluebirdjs.com/docs/api/promise.map.html) callback (for e.g. Bluebird's .map, or .mapSeries).
  * 1% it is a bug in calling `Promise.reject(new Error)` **requires valid Error instance**. Avoid `throw`ing errors - while bluebird is pretty awesome at handling this, it's too easy to `throw` from a different async context. The result can be a meaningless stack traces. Enable LongStackTraces to get some hint as to where it went haywire, or promisify the async code you're likely calling & plug it into your Promise chain.

#### Make sure to read the [install guide for Bluebird](http://bluebirdjs.com/docs/install.html) - look for long stack trace support.

#### [View Diff of PR #3](https://github.com/justsml/escape-from-callback-mountain/pull/3/files?diff=split&w=1)
#### Preview of Diff:
![image](https://cloud.githubusercontent.com/assets/397632/25925515/4960251c-35a6-11e7-94a9-babe67a05c84.png)

