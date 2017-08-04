## Meets requirements/goals?
- [ ] Reads like a story
- [ ] No ad hoc logic (`if`'s tangled up with function calls inside other functions)
- [ ] Uniform pattern/interface for synchronous vs. asynchronous code
- [ ] Consistent async pattern (related to above)
- [x] Uniform Module/Function Interface (Monadic?)
- [x] Flat & Highly Modular
- [x] Function [Complexity score](https://dzone.com/articles/measuring-code-complexity) less than 9 (w/ 1-2 exceptions)
- [ ] [Entangled Code Paths](#entangled-code-paths) (related to previous)
- [ ] Immutable (or treats values as immutable)
- [x] Mostly stateless


> Despite missing my requirements, this mix of modular JS + `async`/`await` is still quite readable to an experienced developer. 
This pattern may be the best start for those already familiar with Object Oriented Programming. **Essentially it gets really close to my design goals, without using an execution pipeline.**

# [Code](https://github.com/justsml/escape-from-callback-mountain/blob/master/src/auth.fp.await.js)
![image](https://user-images.githubusercontent.com/397632/28989680-3a9e1e2c-7934-11e7-9f95-ebcb2dcc1e55.png)
