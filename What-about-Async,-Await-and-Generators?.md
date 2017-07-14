## Lions, tigers and bears!

> If you have already read [this projects' README](https://github.com/justsml/escape-from-callback-mountain) you may think I'm a shill for the Promises lobby. I insist I'm not. Promises are **only great** when used as a **function-chaining tool**. Otherwise you end up entangling your logical steps. Avoid this by following the guidelines I lay out in this article: [4 interchangeable techniques for function chaining](http://www.danlevy.net/2017/03/10/functional-javascript-composition/).


I have seen what feels like 1,000 articles on how Async/Await killed Promises, "victory!" Right?

Not so fast.

While there are a few excellent articles appropriately skeptical of async/await, such as [ES7 async functions - a step in the wrong direction
](https://spion.github.io/posts/es7-async-await-step-in-the-wrong-direction.html)

Most of the press out there seems closer to articles like [From Promise API to Async-Await](https://nulogy.com/who-we-are/company-blog/articles/from-promises-api-to-async-await/) and 
[6 Reasons Why JavaScript’s Async/Await Blows Promises Away](https://hackernoon.com/6-reasons-why-javascripts-async-await-blows-promises-away-tutorial-c7ec10518dd9)

The issue with these articles? They use weak Promise examples, and are usually too oversimplified to make any real conclusion.

Here's how I might [refactor one of those code samples](https://gist.github.com/justsml/cfe7bcd4a2be32d4c9835b10c05eec3d/revisions?diff=split#diff-84be05212be8a9f0987f78fb81eae423):

![image](https://user-images.githubusercontent.com/397632/27981270-1fc3bd44-6347-11e7-874f-2e466d6f6760.png)

Also, this kind of anti-promise "debugging sucks" rhetoric is getting old:
![image](https://user-images.githubusercontent.com/397632/27981796-35e149fe-634f-11e7-8389-aad98d1f814a.png)

## Essentially, `async/await` is a step backwards for JS & it's current patterns.

Simple examples don't prove any patterns' superiority, however currently the Async/Await feature itself is hampered by requiring `.then()` syntax **when outside an `async function`.**  It requires extra keywords to create a different kind of `function` for async vs. sync. 

My approach combines everything you love from `Array.prototype`, `.map`, `.filter`, `.find`, etc. with an identical interface for sync & async: `.then()`. By "My approach" I mean BluebirdJS ;) 

Where Promises are Functional in nature, `async`/`await` is more imperative and tends to be less chain-able. 
This results in less parallelizable code - abandoning much of the advantage of modern JavaScript.
 
Perhaps most annoying about `async/await` and `generators` is the initial version may seem great. (Simple 'straw-man' examples are the bread & butter of blogs.) 
Maybe it's even "simple" to read (ahem, warning: your code always looks simple to you).

Inevitably the imperative code encouraged by `async`, `await` and generators results in a soup of ad hoc logic and `await`'ed values. If you ask 10 developers to solve a problem this way and you'll get 10 different patterns. 

#### Functional JS produces strikingly similar results between developers



