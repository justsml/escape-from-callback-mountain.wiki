## Lions, tigers and bears!

I have seen what feels like 1,000 articles on how Async/Await killed Promises, victory!

While there are a few excellent articles appropriately skeptical of async/await, such as [ES7 async functions - a step in the wrong direction
](https://spion.github.io/posts/es7-async-await-step-in-the-wrong-direction.html)

Most of the press out there seems closer to articles like [From Promise API to Async-Await](https://nulogy.com/who-we-are/company-blog/articles/from-promises-api-to-async-await/) and 
[6 Reasons Why JavaScript’s Async/Await Blows Promises Away](https://hackernoon.com/6-reasons-why-javascripts-async-await-blows-promises-away-tutorial-c7ec10518dd9)

## `async/await` is a step backwards for JS & it's current patterns. 

Simple examples are not the problem, the Async/Await feature itself is too flexible, allowing poorly thought-out code. 

Perhaps more sinister, the initial version may seem great - even if only running single-threaded. 
Inevitably as time passes, features are added and before long you have a mess. ("Let's add a permissions check, stick it before `profile.update()`; add a special logging call there too..." - Ahem, please just stop smashing crap together & committing.) 


