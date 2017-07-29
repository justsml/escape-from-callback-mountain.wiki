> My goal is to explore and research better language [Functional Programming (wikipedia)](https://en.wikipedia.org/wiki/Functional_programming) patterns in JavaScript. 

#### Screenshots below illustrate the most [common "Promise" anti-patterns](#code-reviews)

## PREFACE

Google's search algorithm is holding Promises back. Let me explain the situation.

Since being brought into the JS world (popularly with Q, jQuery, et al.) `Promises` and it's overused sibling `Deferred` suffered from having a number of incompatible and competing APIs. 

If your only experience with "Promishes" was with **`jQuery.ajax`, `dojo.deferred`, or the dreaded `Q` library.** Delete what you think you know. They are either just plain **broken**, or feature **incompatible Promise/A+** behavior (not ideal for Functional JS Method Chaining...)

Years ago, I completely despised Promises. Thought they were an "unnatural" somehow. After much hand-wringing about `async`/`await`'s lack of availability, I learned about BluebirdJS's version of Promises. It literally fixed every problem I was having **after I spent 10 minutes with their docs**. I now deeply appreciate how versatile, readable, & scalable (modern) Promises can be.

I have to remind myself:
#### `Promises(2010) !== Promises(2017)`. 

The following is a code review of (mostly) old articles. To be clear, **nothing I've laid out is personal or even directed at the original authors.** 
This is meant to help JavaScript developers better identify flaws in Promise-based code. Trust me, you'll find weaknesses.

##### "Promish" Issues (and how to identify them)

### Code Reviews

1. [CallbackHell.com](#callbackhellcom)
1. [StrongLoop](#strongloop)
1. [RisingStack](#risingstack)
1. [Q Library](#qlibrary)

--------------------------
### CallbackHell.com
> **CREDIT:** http://callbackhell.com/
![image](https://cloud.githubusercontent.com/assets/397632/25830910/97f8394c-341d-11e7-8eb3-46a13a085b83.png)

----------------------
### StrongLoop
> **CREDIT:** https://strongloop.com/strongblog/node-js-callback-hell-promises-generators/
![image](https://cloud.githubusercontent.com/assets/397632/25831443/5dbb15fc-3421-11e7-96d6-0e37bdaafc1c.png)


----------------
### RisingStack
> **CREDIT:** https://blog.risingstack.com/node-js-async-best-practices-avoiding-callback-hell-node-js-at-scale/
This is a pretty solid article. I only have 1 concern:

![image](https://cloud.githubusercontent.com/assets/397632/25830851/2eea5548-341d-11e7-946d-05f4cfc692d5.png)

------------------------
### Q Library
> **CREDIT:** https://github.com/kriskowal/q

The Q library is one of the most used & oldest to be associated with "Promises." Hence it suffers from aging examples and it's need to maintain backwards compatibility.
**I say "associated with 'Promises'" since I feel Q is really about the `deferred` pattern.**

It may resemble Promises, however I insist it ain't. It has far too large a surface area for all the wrong reasons. Also the naming convention inconsistently abbreviates names, making it harder to memorize the interface. Methods like `when` and `done` are not necessary.

Bottom line: the `deferred` pattern is a painful anti-pattern - it improves virtually nothing over the typical callback approach. 

![q first example](https://cloud.githubusercontent.com/assets/397632/25921328/3dd1bbf2-3592-11e7-91db-ec90f7044f9d.png)

![q xmlHTTP deferred anti-pattern](https://cloud.githubusercontent.com/assets/397632/25920616/c7d807fa-358f-11e7-98c7-d77781672656.png)

----------------


One more thing, my work likely has bugs or quality issues - please [file an issue here](https://github.com/justsml/escape-from-callback-mountain/issues/new) - always appreciated!


> I know we wouldn't be where we are without the early work of those libraries/authors. I came upon these anti-patterns by writing my fair share of them 😞, as I'm sure many other JS developers have as well. 


> If I sound frustrated, it's only with search results' **bias for 7-10 year-old articles and tools**. This causes new devs to find & learn those bad patterns, and then they blog 'fresh' articles on it. This makes it seem like there's consensus - in the wrong direction.

**It's like a #FakeNews feedback loop, but for shite code.** Probably still the Russians somehow...
