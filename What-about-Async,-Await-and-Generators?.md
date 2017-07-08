## Lions, tigers and bears!

I have seen what feels like 1,000 articles on how Async/Await killed Promises, "victory!" Right?

Not so fast.

While there are a few excellent articles appropriately skeptical of async/await, such as [ES7 async functions - a step in the wrong direction
](https://spion.github.io/posts/es7-async-await-step-in-the-wrong-direction.html)

Most of the press out there seems closer to articles like [From Promise API to Async-Await](https://nulogy.com/who-we-are/company-blog/articles/from-promises-api-to-async-await/) and 
[6 Reasons Why JavaScript’s Async/Await Blows Promises Away](https://hackernoon.com/6-reasons-why-javascripts-async-await-blows-promises-away-tutorial-c7ec10518dd9)

The issue with these articles? They use weak Promise examples, and are usually too oversimplified to make any real conclusion.

Here's how I might [refactor one of those code samples](https://gist.github.com/justsml/cfe7bcd4a2be32d4c9835b10c05eec3d/revisions?diff=split#diff-84be05212be8a9f0987f78fb81eae423):

![image](https://user-images.githubusercontent.com/397632/27981270-1fc3bd44-6347-11e7-874f-2e466d6f6760.png)


## Essentially, `async/await` is a step backwards for JS & it's current patterns.

Simple examples are merely distracting, the Async/Await feature itself is too flexible, allowing poorly thought-out spaghetti code. 


Perhaps more sinister, the initial version may seem great - even if only running single-threaded. 
Inevitably as time passes, features are added and before long you have a mess. ("Let's add a permissions check, stick it before `profile.update()`; add a special logging call there too..." - please just stop smashing crap together & committing.)


