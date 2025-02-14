
Everything needs to be strongly typed. When done right, bugs are rare, and code usually just works. There are many times where I've spent days writing a massive amount of code to implement a new feature or rearchitect something, and when I finally get done and try running it, it just works.

At first the temptation is always to try to make Typescript allow all of Javascript's dynamic typing, but not everything that can be done in Javascript always should be done. I've found that it is much simpler to just work with Typescript's typing the way it prefers. That tends to be a lot of objects and interfaces, clear separation of concerns, and strictly rigid type signatures.

- Use null as the negative of an object, instead of false. Returning false messes with types, and doesn't work with `?.` and `??`.
- Use Promises and async/await. It makes handling async operations so much simpler.
- Argument position shouldn't change. Don't have an options object OR callback as the third argument if the options object pushes the callback to the fourth argument. Overloads are supported in typescript but it's more about working with the types once you get into the function. 

While it may be less flexible, it is a lot more readable and reliable, in my opinion.

