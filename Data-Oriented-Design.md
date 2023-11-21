_"Data dominates. If you've chosen the right data structures and organized things well, the algorithms will almost always be self-evident. Data structures, not algorithms, are central to programming." - Rob Pike_

**Design Philosophy:**

* If you don't understand the data, you don't understand the problem.
* All problems are unique and specific to the data you are working with.
* Data transformations are at the heart of solving problems. Each function, method and work-flow must focus on implementing the specific data transformations required to solve the problems.
* If your data is changing, your problems are changing. When your problems are changing, the data transformations needs to change with it.
* Uncertainty about the data is not a license to guess but a directive to STOP and learn more.
* Solving problems you don't have, creates more problems you now do.
* If performance matters, you must have mechanical sympathy for how the hardware and operating system work.
* Minimize, simplify and REDUCE the amount of code required to solve each problem. Do less work by not wasting effort.
* Code that can be reasoned about and does not hide execution costs can be better understood, debugged and performance tuned.
* Coupling data together and writing code that produces predictable access patterns to the data will be the most performant.
* Changing data layouts can yield more significant performance improvements than changing just the algorithms.
* Efficiency is obtained through algorithms but performance is obtained through data structures and layouts.

**Resources:**

[Data-Oriented Design and C++](https://www.youtube.com/watch?v=rX0ItVEVjHc) - Mike Acton  
[Efficiency with Algorithms, Performance with Data Structures](https://www.youtube.com/watch?v=fHNmRkzxHWs) - Chandler Carruth

---

### Interface And Composition Design

**Design Philosophy:**

* Interfaces give programs structure.
* Interfaces encourage design by composition.
* Interfaces enable and enforce clean divisions between components.
    * The standardization of interfaces can set clear and consistent expectations.
* Decoupling means reducing the dependencies between components and the types they use.
    * This leads to correctness, quality and performance.
* Interfaces allow you to group concrete types by what they do.
    * Don't group types by a common DNA but by a common behavior.
    * Everyone can work together when we focus on what we do and not who we are.
* Interfaces help your code decouple itself from change.
    * You must do your best to understand what could change and use interfaces to decouple.
    * Interfaces with more than one method have more than one reason to change.
    * Uncertainty about change is not a license to guess but a directive to STOP and learn more.
* You must distinguish between code that:
    * defends against fraud vs protects against accidents

**Validation:**

Use an interface when:  
* users of the API need to provide an implementation detail.
* API’s have multiple implementations they need to maintain internally.
* parts of the API that can change have been identified and require decoupling.

Don't use an interface:  
* for the sake of using an interface.
* to generalize an algorithm.
* when users can declare their own interfaces.
* if it's not clear how the interface makes the code better.

**Resources:**

[Methods, interfaces and Embedding](https://www.ardanlabs.com/blog/2014/05/methods-interfaces-and-embedded-types.html) - William Kennedy  
[Composition with Go](https://www.ardanlabs.com/blog/2015/09/composition-with-go.html) - William Kennedy  
[Reducing type hierarchies](https://www.ardanlabs.com/blog/2016/10/reducing-type-hierarchies.html) - William Kennedy  
[Interface pollution in Go](https://medium.com/@rakyll/interface-pollution-in-go-7d58bccec275) - Burcu Dogan  
[Application Focused API Design](https://www.ardanlabs.com/blog/2016/11/application-focused-api-design.html) - William Kennedy  
[Avoid interface pollution](https://www.ardanlabs.com/blog/2016/10/avoid-interface-pollution.html) - William Kennedy  
[Interface Values Are Valueless](https://www.ardanlabs.com/blog/2018/03/interface-values-are-valueless.html) - William Kennedy    
[Interface Semantics](https://www.ardanlabs.com/blog/2017/07/interface-semantics.html) - William Kennedy    

---

### Package-Oriented Design

Back in the year 2000, Brian Kerrnighan was asked the following question.

“Can you tell us about the worst features of C, from your point of view”?

This was Brian’s response:

“I think that the real problem with C is that it doesn’t give you enough mechanisms for structuring really big programs, for creating "firewalls" within programs so you can keep the various pieces apart. It’s not that you can’t do all of these things, that you can’t simulate object-oriented programming or other methodology you want in C. You can simulate it, but the compiler, the language itself, isn't giving you any help.”

After reading Brian’s response, it’s clear that packaging in Go is the solution to the problem Brian describes. So when thinking about packaging, think about how packages create firewalls between the different parts of the project.

As a general rule, a package should have a clear purpose and not contain a set of different pieces of functionality. Examples of packages that provide are http, net, fmt, and json. Examples of packages that contain are utils, common, helpers, and the very worse one, models.

If a project has a package that maintains a common set of types, that project is doomed to fail. Why?

Because a project in Go is not a monolithic collection of code as seen in other languages. It’s a collection of packages that each expose a purposeful API that work and integrate together to solve the business problem. It’s important to change the idea that a type system belongs to a project. Switch to the idea that a type system belongs to a package. This will allow packages to be properly isolated and available for change without those changes creating large cascading code breakages throughout the project.

That needs to be a goal.

#### Everything Is A Data Transformation

Think about any line of code you have ever written. That line of code can only be doing one of three things.

* Allocating memory
* Reading memory
* Writing memory

That’s it. To take this to the next level, what’s being allocated, read, and written is just numbers. All of these reads and writes of numbers cause everything to happen all around the planet.

Now think about any function you have ever written. In the end, that function is doing only one thing, a data transformation. Functions take input, they transform that input, and produce output. The input can come from parameters that are passed in or pulled from inside the function. The output can be returned from the function or passed from inside the function.

Each package represents an API and creates firewalls between the different parts of the project. The public API is represented by functions that are exported from the package. These functions provide data transformations that accept data as input and return data as output. The type system exists to allow the flow of data in and out of the package via the API. Therefore each package needs its own type system for the API it is providing.

#### Polymorphism

Polymorphism plays a role in API design and it needs to be understood. This is the definition of polymorphism I use.

“Polymorphism means a piece of code changes its behavior based on the concrete data it’s operating on.”

When designing an API there are two choices. The API can ask for data based on what the data is (concrete type) or based on what the data can do (interface type). When using an interface type, the API can be considered a polymorphic API.

When a method is executed from an interface value, it’s polymorphism because that method call changes its behavior depending on the concrete data stored inside the interface. It can also be called runtime polymorphism because it’s not until runtime that it is known what the behavior will be. Go also supports compile time polymorphism with the introduction of generics.

A generic function is also a polymorphic function. A generic type represents a concrete type that will be known at compile time. The nice thing about a generic type is code gets to be written as if the generic type is a concrete type. This makes code easier to read and avoids the need for the reflect package and API.

As a general rule, don’t design with interfaces, discover them. Start with concrete types and then identify if the function can be polymorphic. This will allow for identifying if the polymorphism should be runtime or compile-time and if runtime, defining the most precise interface (method-set of behavior) as required.

Whatever the choice, the types the API needs to allow the data flow must be defined by the package itself and not outside the package.

#### Language Mechanics

* Packaging directly conflicts with how we have been taught to organize source code in other languages.
* In other languages, packaging is a feature that you can choose to use or ignore.
* You can think of packaging as applying the idea of firewalls on a source tree.
* All packages are "first class," and the only hierarchy is what you define in the source tree for your project.
* There needs to be a way to “open” parts of the package to the outside world.
* Two packages can’t cross-import each other. Imports are a one way street. 

#### Design Philosophy

* **To be purposeful, packages must provide, not contain.**
    * Packages must be named with the intent to describe what it provides.
    * Packages must not become a dumping ground of disparate concerns.
* **To be usable, packages must be designed with the user as their focus.**
    * Packages must be intuitive and simple to use.
    * Packages must respect their impact on resources and performance.
    * Packages must protect the user’s application from cascading changes.
    * Packages must prevent the need for type assertions to the concrete.
    * Packages must reduce, minimize and simplify its code base.
* **To be portable, packages must be designed with reusability in mind.**
    * Packages must aspire for the highest level of portability.
    * Packages must reduce setting policy when it’s reasonable and practical.
    * Packages must not become a single point of dependency.