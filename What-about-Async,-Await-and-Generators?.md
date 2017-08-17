## Lions, tigers and bears!

> If you have already read [this projects' README](https://github.com/justsml/escape-from-callback-mountain) you may think I'm a shill for the Promises lobby. I insist I'm not. Promises are **only great** when used as a **function-chaining tool**. Otherwise you end up entangling your logical steps. Avoid this by following the guidelines I lay out in this article: [4 interchangeable techniques for function chaining](http://www.danlevy.net/2017/03/10/functional-javascript-composition/).

I have seen what feels like 1,000 articles on how Async/Await killed Promises, "victory!" Right? (_links below_)

Not so fast.

Simple examples don't prove any patterns' superiority, and most avoid key differences. Async/Await is currently hampered by 2 different `function` style for async vs. sync, `await` requiring `.then()` **when outside an `async function`,** plus the `async` keyword should be dropped. (If I had a magic wand, `await` is all you need for async and sync.)

`Async`/`await` fails to take advantage of array-methods. My 'Functional River' pattern combines **what you love from `Array.prototype`**, `.map`, `.filter`, `.find`, etc. with an **identical interface** for sync & async: **`.then()`.** [ Disclaimer: "My approach" === BluebirdJS ;) ]

Where Promises are Functional in nature, `async`/`await` is more imperative and tends to be less chain-able. 
This results in less parallelizable code - abandoning much of the advantage of modern JavaScript.
 
Perhaps most insidious about `async/await` and `generators` is that your first prototype will seem great. (Simple 'straw-man' examples are the bread & butter of blogs.) 
Maybe it's even "simple" to read (ahem, warning: **your** code always looks simple to you).
Inevitably the imperative code encouraged by `async`, `await` (and generators) results in a soup of ad hoc logic and `await`'ed values. If you ask 10 developers to solve a problem this way, you'll get 10 different patterns. 

#### Functional JS produces strikingly similar results between developers


While there are a few excellent articles appropriately skeptical of async/await, such as [ES7 async functions - a step in the wrong direction
](https://spion.github.io/posts/es7-async-await-step-in-the-wrong-direction.html)

Most of the press out there seems closer to articles like [From Promise API to Async-Await](https://nulogy.com/who-we-are/company-blog/articles/from-promises-api-to-async-await/) and 
[6 Reasons Why JavaScript’s Async/Await Blows Promises Away](https://hackernoon.com/6-reasons-why-javascripts-async-await-blows-promises-away-tutorial-c7ec10518dd9)

The issue with these articles? They use weak Promise examples, and are usually too oversimplified to make any real conclusion.

Here's how I might [refactor one of those straw-code samples](https://gist.github.com/justsml/cfe7bcd4a2be32d4c9835b10c05eec3d/revisions?diff=split#diff-84be05212be8a9f0987f78fb81eae423):

![image](https://user-images.githubusercontent.com/397632/27981270-1fc3bd44-6347-11e7-874f-2e466d6f6760.png)

##### Also, this kind of anti-promise "debugging sucks" rhetoric is getting old:
![image](https://user-images.githubusercontent.com/397632/27981796-35e149fe-634f-11e7-8389-aad98d1f814a.png)

## Essentially, `async/await` is a step backwards for JS & it's current patterns.

--------------
#### Alternate Examples

* [Callbacks](/justsml/escape-from-callback-mountain/blob/master/src/auth.callbacks.js)
* [Async/Await](/justsml/escape-from-callback-mountain/blob/master/src/auth.async.js)
* [Async/Await + FP](/justsml/escape-from-callback-mountain/blob/master/src/auth.fp.await.js)
* [Functional Promises/Functional River](/justsml/escape-from-callback-mountain/blob/master/src/auth.fp.js)

#### Comparison of Techniques
![comparison-of-techniques](https://user-images.githubusercontent.com/397632/29390689-341b159e-82af-11e7-9ae5-40ed7393a4d3.png)

--------------

