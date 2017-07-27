#### My goal is to explore and research better language patterns in JavaScript. 

Google's search algorithm is holding Promises back. Let me explain the situation.

Since being brought into the JS world (popularly with jQuery, et al.) `Promises` and it's overused sibling `Deferred` suffered from having a number of incompatible and competing APIs. 

Many developers' only experience with "Promishes" was with libraries like **`jQuery.ajax`, `dojo.deferred`, and the dreaded `Q` library.** They are either plain **broken**, or feature **incompatible Promise/A+** behavior (not ideal for Functional JS Method Chaining.)

#### I cannot repeat it enough: `Promises(2010) !== Promises(2017)`. 

> If I sound frustrated, it's only with search results' **bias for 7-10 year-old articles and tools**. This causes new devs to find & learn those bad patterns, and then they blog 'fresh' articles on it. This makes it seem like there's consensus - in the wrong direction.

**It's like a #FakeNews feedback loop, but for shite code.** Probably still the Russians somehow...

> I fully appreciate that we wouldn't be where we are without the early work of those libraries/authors. Anyway, I'm guilty of writing the same anti-patterns I criticize below, as I'm sure many JS developers are as well. **Nothing I've laid out is personal or even directed at the original authors.** I'm merely attempting a loose code review, and I hope to pass along an understanding of my priorities, red flags, & critical thinking.

##### "Promishe" Issues (and how to identify them)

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
