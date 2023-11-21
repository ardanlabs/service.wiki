## Design Guidelines

You must develop a design philosophy that establishes a set of guidelines. This is more important than developing a set of rules or patterns you apply blindly. Guidelines help to formulate, drive and validate decisions. You can't begin to make the best decisions without understanding the impact of your decisions. Every decision you make, every line of code you write comes with trade-offs.

* Philosophy
    * [Prepare Your Mind](https://github.com/ardanlabs/service/tree/master/topics/go#prepare-your-mind)
    * [Legacy Software](https://github.com/ardanlabs/service/tree/master/topics/go#legacy-software)
    * [Mental Models](https://github.com/ardanlabs/service/tree/master/topics/go#mental-models)
    * [Productivity vs Performance](https://github.com/ardanlabs/service/tree/master/topics/go#productivity-vs-performance)
    * [Correctness vs Performance](https://github.com/ardanlabs/service/tree/master/topics/go#correctness-vs-performance)
    * [Rules](https://github.com/ardanlabs/service/tree/master/topics/go#rules)
    * [Senior vs Junior Developers](https://github.com/ardanlabs/service/tree/master/topics/go#senior-vs-junior-developers)
    * [Design Philosophy](https://github.com/ardanlabs/service/tree/master/topics/go#design-philosophy)
* Guidelines
    * [Data Oriented Design](https://github.com/ardanlabs/service/tree/master/topics/go#data-oriented-design)
    * [Interface And Composition Design](https://github.com/ardanlabs/service/tree/master/topics/go#interface-and-composition-design)
    * [Package Oriented Design](https://github.com/ardanlabs/service/tree/master/topics/go#package-oriented-design)

---

### Prepare Your Mind

**Somewhere Along The Line**  
* We became impressed with programs that contain large amounts of code.
* We strived to create large abstractions in our code base.
* We forgot that the hardware is the platform.
* We lost the understanding that every decision comes with a cost.

**These Days Are Gone**  
* We can throw more hardware at the problem.
* We can throw more developers at the problem.

**Open Your Mind**  
* Technology changes quickly but people's minds change slowly.
* Easy to adopt new technology but hard to adopt new ways of thinking.

**Interesting Questions - What do they mean to you?**  
* Is it a good program?
* Is it an efficient program?
* Is it correct?
* Was it done on time?
* What did it cost?

**Aspire To**  
* Be a champion for quality, efficiency and simplicity.
* Have a point of view.
* Value introspection and self-review.

---

### Reading Code

Go is a language that focuses on code being readable as a first principle.

**Quotes**

_“If most computer people lack understanding and knowledge, then what they will select will also be lacking.” - Alan Kay_

_"The software business is one of the few places we teach people to write before we teach them to read." - Tom Love (inventor of Objective C)_

_"Code is read many more times than it is written." - Dave Cheney_

_"Programming is, among other things, a kind of writing. One way to learn writing is to write, but in all other forms of writing, one also reads. We read examples both good and bad to facilitate learning. But how many programmers learn to write programs by reading programs?" - Gerald M. Weinberg_

_"Skill develops when we produce, not consume." - Katrina Owen_

---

### Legacy Software

Do you care about the legacy you are leaving behind?

**Quotes**

_"There are two kinds of software projects: those that fail, and those that turn into legacy horrors." - Peter Weinberger (inventor of AWK)_

_"Legacy software is an unappreciated but serious problem. Legacy code may be the downfall of our civilization." - Chuck Moore (inventor of Forth)_

_"Few programmers of any experience would contradict the assertion that most programs are modified in their lifetime. Why then do we rarely find a program that contains any evidence of having been written with an eye to subsequent modification." - Gerald M. Weinberg_

_"We think awful code is written by awful devs. But in reality, it's written by reasonable devs in awful circumstances." - Sarah Mei_

_"There are many reasons why programs are built the way they are, although we may fail to recognize the multiplicity of reasons because we usually look at code from the outside rather than by reading it. When we do read code, we find that some of it gets written because of machine limitations, some because of language limitations, some because of programmer limitations, some because of historical accidents, and some because of specifications—both essential and inessential." - Gerald M. Weinberg_

---

### Mental Models

You must constantly make sure your mental model of the code you are writing and maintaining is clear. When you can't remember where a piece of logic is or you can't remember how something works, you’re losing your mental model of the code. This is a clear indication that you need to refactor the code. Focus time on structuring code that provides the best mental model possible and during code reviews validate your mental models are still intact.

How much code do you think you can maintain in your head? I believe asking a single developer to maintain a mental model of more than one ream of copy paper (~10k lines of code) is asking a lot. If you do the math, it takes a team of 100 people to work on a code base that hits a million lines of code. That’s 100 people that need to be coordinated, grouped, tracked and in a constant feedback loop of communication.

**Quotes**

_"Let's imagine a project that's going to end up with a million lines of code or more. The probability of those projects being successful in the United States these days is very low - well under 50%. That's debatable." - Tom Love (inventor of Objective C)_

_"100k lines of code fit inside a box of paper." - Tom Love (inventor of Objective C)_

_"One of our many problems with thinking is “cognitive load”: the number of things we can pay attention to at once. The cliche is 7±2, but for many things it is even less. We make progress by making those few things be more powerful." - Alan Kay_

_"The hardest bugs are those where your mental model of the situation is just wrong, so you can't see the problem at all." - Brian Kernighan_

_"Everyone knows that debugging is twice as hard as writing a program in the first place. So if you're as clever as you can be when you write it, how will you ever debug it?" - Brian Kernighan_

_"Debuggers don't remove bugs. They only show them in slow motion." - Unknown_

_"Fixing bugs is just a side effect. Debuggers are for exploration." - @Deech (Twitter)_

**Resources:**

[The Magical Number Seven, Plus or Minus Two](https://en.wikipedia.org/wiki/The_Magical_Number_Seven,_Plus_or_Minus_Two) - Wikipedia  
[Psychology of Code Readability](https://medium.com/@egonelbre/psychology-of-code-readability-d23b1ff1258a) - Egon Elbre  

---

### Productivity vs Performance

Productivity and performance both matter, but in the past you couldn’t have both. You needed to choose one over the other. We naturally gravitated to productivity, with the idea or hope that the hardware would resolve our performance problems for free. This movement towards productivity has resulted in the design of programming languages that produce sluggish software that is outpacing the hardware’s ability to make them faster.

By following Go’s idioms and a few guidelines, we can write code that can be reasoned about by average developers. We can write software that simplifies, minimizes and reduces the amount of code we need to write to solve the problems we are working on. We don’t have to choose productivity over performance or performance over productivity anymore. We can have both.

**Quotes**

_"The hope is that the progress in hardware will cure all software ills. However, a critical observer may observe that software manages to outgrow hardware in size and sluggishness. Other observers had noted this for some time before, indeed the trend was becoming obvious as early as 1987." - Niklaus Wirth_

_"The most amazing achievement of the computer software industry is its continuing cancellation of the steady and staggering gains made by the computer hardware industry." - Henry Petroski (2015)_

_"The hardware folks will not put more cores into their hardware if the software isn’t going to use them, so, it is this balancing act of each other staring at each other, and we are hoping that Go is going to break through on the software side.” - Rick Hudson (2015)_

_"C is the best balance I've ever seen between power and expressiveness. You can do almost anything you want to do by programming fairly straightforwardly and you will have a very good mental model of what's going to happen on the machine; you can predict reasonably well how quickly it's going to run, you understand what's going on .... - Brian Kernighan (2000)_

_"The trend in programming language design has been to create languages that enhance software reliability and programmer productivity. What we should do is develop languages alongside sound software engineering practices so the task of developing reliable programs is distributed throughout the software lifecycle, especially into the early phases of system design." - Al Aho (2009)_

---

### Correctness vs Performance

You want to write code that is optimized for correctness. Don't make coding decisions based on what you think might perform better. You must benchmark or profile to know if code is not fast enough. Then and only then should you optimize for performance. This can't be done until you have something working.

Improvement comes from writing code and thinking about the code you write. Then refactoring the code to make it better. This requires the help of other people to also read the code you are writing. Prototype ideas first to validate them. Try different approaches or ask others to attempt a solution. Then compare what you have learned.

Too many developers are not prototyping their ideas first before writing production code. It’s through prototyping that you can validate your thoughts, ideas and designs. This is the time when you can break down walls and figure out how things work. Prototype in the concrete and consider contracts after you have a working prototype.

Refactoring must become part of the development cycle. Refactoring is the process of improving the code from the things that you learn on a daily basis. Without time to refactor, code will become impossible to manage and maintain over time. This creates the legacy issues we are seeing today.

**Quotes**

_"Make it correct, make it clear, make it concise, make it fast. In that order." - Wes Dyer_

_"Good engineering is less about finding the "perfect" solution and more about understanding the tradeoffs and being able to explain them." - JBD_

_"Choosing the right limitations for a certain problem domain is often much more powerful than allowing anything." - Jason Moiron_

_"The correctness of the implementation is the most important concern, but there is no royal road to correctness. It involves diverse tasks such as thinking of invariants, testing and code reviews. Optimization should be done, but not prematurely." - Al Aho (inventor of AWK)_

_"The basic ideas of good style, which are fundamental to write clearly and simply, are just as important now as they were 35 years ago. Simple, straightforward code is just plain easier to work with and less likely to have problems. As programs get bigger and more complicated, it's even more important to have clean, simple code." - Brian Kernighan_

_"Problems can usually be solved with simple, mundane solutions. That means there's no glamorous work. You don't get to show off your amazing skills. You just build something that gets the job done and then move on. This approach may not earn you oohs and aahs, but it lets you get on with it." - Jason Fried_

**Resources:**

[Prototype your design!](https://www.youtube.com/watch?v=vLxX3yZmw5Q) - Robert Griesemer

---

### Rules

* Rules have costs.
* Rules must pull their weight - Don’t be clever (high level).
* Value the standard, don’t idolize it.
* Be consistent!
* Semantics convey ownership.

**Quotes**

_"An architecture isn't a set of pieces, it's a set of rules about what you can expect of them." - Michael Feathers_

**Resources:**

[The Philosophy of Google's C++ Code](https://www.youtube.com/watch?v=NOCElcMcFik) - Titus Winters

---

### Senior vs Junior Developers

What is the difference between a Senior and Junior developer?

**Quotes**

_"You are personally responsible for the software you write." - Stephen Bourne (Bourne shell)_

_"And the difference between juniors+seniors to those who are in-between, is the confidence to ask "dumb" questions." - Natalie Pistunovich_

_"Mistakes are an inevitable consequence of doing something new and, as such, should be seen as valuable; without them, we'd have no originality." - Ed Catmull (President of Pixar)_

_"It takes considerable knowledge just to realize the extent of your own ignorance." - Thomas Sowell_

_"If you don’t make mistakes, you’re not working on hard enough problems." - Frank Wilczek_

_"Don’t cling to a mistake because you spent so much time making it." - Aubrey de Grey_

---

### Design Philosophy

You can't look at a piece of code, function or algorithm and determine if it smells good or bad without a design philosophy. These four major categories are the basis for code reviews and should be prioritized in this order: Integrity, Readability, Simplicity and then Performance. You must consciously and with great reason be able to explain the category you are choosing.

---

#### Integrity

**_We need to become very serious about reliability._**

There are two driving forces behind integrity:  
* Integrity is about every allocation, read and write of memory being accurate, consistent and efficient. The type system is critical to making sure we have this `micro` level of integrity.
* Integrity is about every data transformation being accurate, consistent and efficient. Writing less code and error handling is critical to making sure we have this `macro` level of integrity.

**Write Less Code:**

There have been studies that have researched the number of bugs you can expect to have in your software. The industry average is around 15 to 50 bugs per 1000 lines of code. One simple way to reduce the number of bugs, and increase the integrity of your software, is to write less code.

Bjarne Stroustrup stated that writing more code than you need results in `Ugly`, `Large` and `Slow` code:

* `Ugly`: Leaves places for bugs to hide.
* `Large`: Ensures incomplete tests.
* `Slow`: Encourages the use of shortcuts and dirty tricks.

**Error Handling:**

When error handling is treated as an exception and not part of the main code path, you can expect the majority of your critical failures to be due to error handling.

There was a study that looked at a couple hundred bugs in Cassandra, HBase, HDFS, MapReduce, and Redis. The study identified 48 critical failures that fell into these categories.

* 92% : Failures from bad error handling
    * 35% : Incorrect handling
        * 25% : Simply ignoring an error
        * 8% : Catching the wrong exception
        * 2% : Incomplete TODOs
    * 57% System specific
        * 23% : Easily detectable
        * 34% : Complex bugs
* 8% : Failures from latent human errors

**Quotes**

_"Failure is expected, failure is not an odd case. Design systems that help you identify failure. Design systems that can recover from failure." - JBD_

_"Product excellence is the difference between something that only works under certain conditions, and something that only breaks under certain conditions". - Kelsey Hightower_

_"Instability is a drag on innovation." - Yehudah Katz_

**Resources:**

[Software Development for Infrastructure](http://www.stroustrup.com/Software-for-infrastructure.pdf) - Bjarne Stroustrup  
[Normalization of Deviance in Software](http://danluu.com/wat/) - danluu.com  
[Lessons learned from reading postmortems](http://danluu.com/postmortem-lessons/) - danluu.com  
[Technical Debt Quadrant](https://martinfowler.com/bliki/TechnicalDebtQuadrant.html) - Martin Fowler  
[Design Philosophy On Integrity](https://www.ardanlabs.com/blog/2017/02/design-philosophy-on-integrity.html) - William Kennedy  
[Ratio of bugs per line of code](https://www.mayerdan.com/ruby/2012/11/11/bugs-per-line-of-code-ratio) - Dan Mayer  
[Masterminds of Programming](http://dl.acm.org/citation.cfm?id=1592983) - Federico Biancuzzi and Shane Warden  
[Developing Software The Right Way, with Intent and Carefulness](http://ipengineer.net/2017/04/developing-software-the-right-way-with-intent-and-carefulness) - David Gee   
[What bugs live in the Cloud](https://www.usenix.org/system/files/login/articles/login_aug15_08_gunawi.pdf) - usenix.org

---

#### Readability

**_We must structure our systems to be more comprehensible._**

This is about writing simple code that is easier to read and understand without the need of mental exhaustion. Just as important, it's about not hiding the cost/impact of the code per line, function, package and the overall ecosystem it runs in.

[Example Readability Issue](https://cpp.sh/?source=%2F%2F+Example+program+to+show+how+copy+elision+can+make+it+hard+to%0A%2F%2F+read+code+and+understand+its+cost.%0A%0A%23include+%3Ciostream%3E%0A%23include+%3Cstring%3E%0A%0Astruct+Foo+%7B%0A++++Foo()+%7B+std%3A%3Acout+%3C%3C+%22Constructed%22+%3C%3C+std%3A%3Aendl%3B+%7D%0A++++Foo(const+Foo+%26)+%7B+std%3A%3Acout+%3C%3C+%22Copy-constructed%22+%3C%3C+std%3A%3Aendl%3B+%7D%0A++++Foo(Foo+%26%26)+%7B+std%3A%3Acout+%3C%3C+%22Move-constructed%22+%3C%3C+std%3A%3Aendl%3B+%7D%0A++++~Foo()+%7B+std%3A%3Acout+%3C%3C+%22Destructed%22+%3C%3C+std%3A%3Aendl%3B+%7D%0A++%0A++++Foo+operator%3D(const+Foo%26)+%7B+std%3A%3Acout+%3C%3C+%22Assignment-overload%22+%3C%3C+std%3A%3Aendl%3B+return+*this%3B+%7D%0A%7D%3B%0A+%0AFoo+f1()+%7B%0A++++return+Foo()%3B%0A%7D%0A+%0Aint+main()+%7B++%0A%0A++++%2F%2F+How+many+objects+are+created+for+this+construction%3F%0A++++Foo+foo1+%3D+f1()%3B%0A++++std%3A%3Acout+%3C%3C+%22**************************%5Cn%22%3B%0A%0A++++%2F%2F+How+many+objects+are+created+for+this+assignment%3F%0A++++foo1+%3D+f1()%3B%0A++++std%3A%3Acout+%3C%3C+%22**************************%5Cn%22%3B%0A%7D)  

**Code Must Never Lie**

It doesn't matter how fast the code might be if no one can understand or maintain it moving forward.

**Quotes**

_"This is a cardinal sin amongst programmers. If code looks like it’s doing one thing when it’s actually doing something else, someone down the road will read that code and misunderstand it, and use it or alter it in a way that causes bugs. That someone might be you, even if it was your code in the first place." - Nate Finch_

[Code Must Never Lie](https://npf.io/2017/08/lies)

**Average Developer**

You must be aware of who you are on your team. When hiring new people, you must be aware of where the new person falls. Code must be written for the average developer to comprehend. If you are below average for your team, you have the responsibility to work to be average. If you are above average, you have the responsibility to reduce writing clever code and coach/mentor.

**Quotes**

_"Can you explain it to the median user (developer)? as opposed to will the smartest user (developer) figure it out?" - Peter Weinberger (inventor of AWK)_

**Real Machine**

In Go, the underlying machine is a real machine, unlike what you would find in Java or C# with their virtual machine layer. The model of computation is that of the computer. Here is the key, Go gives you direct access to the machine while still providing abstraction mechanisms to allow higher-level ideas to be expressed.

**Quotes**

_"Making things easy to do is a false economy. Focus on making things easy to understand and the rest will follow." - Peter Bourgon_

_"Reducing complexity is more powerful than hiding it." - Chris Hines_

---

#### Simplicity

**_We must understand that simplicity is hard to design and complicated to build._**

This is about hiding complexity. A lot of care and design must go into simplicity because this can cause more problems then good. It can create issues with readability and it can cause issues with performance.

**Complexity Sells Better**

Focus on encapsulation and validate that you're not generalizing or even being too concise. You might think you are helping the programmer or the code but validate things are still easy to use, understand, debug and maintain.

**Quotes**

_"Simplicity is a great virtue but it requires hard work to achieve it and education to appreciate it. And to make matters worse: complexity sells better." - Edsger W. Dijkstra_

_"Everything should be made as simple as possible, but not simpler." - Albert Einstein_

_"You wake up and say, I will be productive, not simple, today." - Dave Cheney_

**Encapsulation**

Encapsulation is what we have been trying to figure out as an industry for 40+ years. Go is taking a slightly new approach with the package. Bringing encapsulation up a level and providing richer support at the language level.

**Quotes**

_Paraphrasing: "Encapsulation and the separation of concerns are drivers for designing software. This is largely based on how other industries handle complexity. There seems to be a human pattern of using encapsulation to wrestle complexity to the ground." - Brad Cox (inventor of Objective C)_

_"The purpose of abstraction is not to be vague, but to create a new semantic level in which one can be absolutely precise." - Edsger W. Dijkstra_

_"A proper abstraction decouples the code so that every change doesn’t echo throughout the entire code base."_ - Ronna Steinburg

_"A good API is not just easy to use but also hard to misuse." - JBD_

_"Computing is all about abstractions. Those below yours are just details. Those above yours are limiting complicated crazy town." - Joe Beda_

**Resources:**

[Simplicity is Complicated](https://www.youtube.com/watch?v=rFejpH_tAHM) - Rob Pike  
[What did Alan Kay mean by, "Lisp is the greatest single programming language ever designed"?](https://www.quora.com/What-did-Alan-Kay-mean-by-Lisp-is-the-greatest-single-programming-language-ever-designed/answer/Alan-Kay-11) - Alan Kay

---

#### Performance

**_We must compute less to get the results we need._**

This is about not wasting effort and achieving execution efficiency. Writing code that is mechanically sympathetic with the runtime, operating system and hardware. Achieving performance by writing less and more efficient code, but staying within the idioms and framework of the language.

**Quotes**

_"Programmers waste enormous amounts of time thinking about, or worrying about, the speed of noncritical parts of their programs, and these attempts at efficiency actually have a strong negative impact when debugging and maintenance are considered. We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil. Yet we should not pass up our opportunities in that critical 3%." — Donald E. Knuth_

_"I don't trust anything until it runs... In fact, I don't trust anything until it runs twice." - Andrew Gelman (one of the greatest living statisticians at Columbia University)._

Rules of Performance:   
    * Never guess about performance.  
    * Measurements must be relevant.  
    * Profile before you decide something is performance critical.  
    * Test to know you are correct.

[Example Benchmark](https://github.com/ardanlabs/gotraining/blob/master/topics/go/testing/benchmarks/basic/basic_test.go)  

**Broad Engineering**

Performance is important but it can't be your priority unless the code is not running fast enough. You only know this once you have a working program and you have validated it. We place those who we think know how to write performant code on a pedestal. We need to put those who write code that is optimized for correctness and performs fast enough on those pedestals.

**Quotes**

_"When we're computer programmers we're concentrating on the intricate little fascinating details of programming and we don't take a broad engineering point of view about trying to optimize the total system. You try to optimize the bits and bytes." - Tom Kurtz (inventor of BASIC)_
     
---

### Micro-Optimizations

Micro-Optimizations are about squeezing every ounce of performance as possible. When code is written with this as the priority, it is very difficult to write code that is readable, simple or idiomatic. You are writing clever code that may require the unsafe package or you may need to drop into assembly.

[Example Micro Optimization](https://play.golang.org/p/D_bImirgXL)

---

### Data-Oriented Design

"Data dominates. If you've chosen the right data structures and organized things well, the algorithms will almost always be self-evident. Data structures, not algorithms, are central to programming." - Rob Pike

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

### Project Structure

When it comes to a project structure, an important rule is to think in terms of layering and not grouping. Layering will provide a clear hierarchy for rules and guidelines to exist. That being said, you can’t have an unlimited number of layers.

There have been several studies over the decades that have come to the same conclusion, the average person can’t maintain more than five things in their head at any given time. When you add things to the project that require a developer to keep more than five things in their head at any given time, you are setting them up for failure. Therefore, the project structure will maintain this rule of five. 

Here are the five outermost layers of the project.

```
Project/  
  |-- app/  
  |-- business/  
  |-- foundation/  
  |-- vendor/  
  |-- zarf/  
```

The name chosen for each layer is important because you want the visualization of the layers to sit properly when looking at the project. You also want names to be as obvious as possible to what code is contained in them. All of this will help developers maintain mental models of the codebase.

Here is a brief description of the outermost layers, their purpose, and what code is contained in them.

####App Layer

The app layer is responsible for code that directly helps with the application concerns of the project. It contains the entry point for all the applications being developed which can be services, frontends, and cli tooling. The code associated with the app layer should be constrained to the following things:

Clean startup and shutdown of the application.
Receive and validate external input via a unique set of data models.
Call into the business layer to process the input.
Return errors to the business layer for processing.
Send positive path responses back to the external caller.

Layers can have layers, and in this project the app layer has three layers:

```
Project/  
  ├─ app/  
    ├─ frontends/  
    ├─ services/  
    ├─ tooling/  
```

**frontends**: This is where the browser based UI for the admin system exists. This service is written in React/NextJS. Eventually a second UI will exist for the customer.

**services**: This is where the backend API services exist. The main service is called sales-api and the sidecar service is called metrics. It’s the sales-api service that we will be building in this book.

**tooling**: This is where the command-line apps exist. These are apps that help administer the system or help with maintaining, managing, and debugging the apps in the project.

####Business Layer

The business layer is responsible for code that directly helps to solve the business problem or provides reusable code that is needed by multiple applications. Choosing to place a reusable package in business vs foundation requires understanding the constraints the package can live within or without. One such constraint is logging. If logging is a requirement, then the reusable package must live in the business layer.

All the packages that live in this layer can be accessed by the application layer and never the other way around. Imports always need to go down into the layers and never up. Imports inside the same layer are allowed, but must be reviewed.

Note: An import between packages is one of the strongest policies that can be established in the project. This decision must be made with care.

The code associated with the business layer should be constrained to the following things:

* Business APIs for CRUD and processing business logic.
* Storage APIs for CRUD and other database specific access.
* Database and transaction support.
* Authentication and Authorization.
* Observability.
* Application support such as middleware.

This layer has three layers:

```
Project/  
  ├─ business/  
    ├─ core/  
    ├─ data/  
    ├─ web/  
```

**core**: This is where the core business packages exist. There is a package for every domain of data that needs to be managed and accessed. These packages can only import each other if there is a foreign data key relationship between the domains.

**data**: This is where the data management packages exist. There is a mix of packages that are specific to the project working with a relational database and some that help abstract data concepts like ordering, paging, and transactions.

**web**: This is where the web specific support packages exist. Things like authentication, authorization, metrics, and middleware. These are reusable by different web applications in the app layer.

####Foundation Layer

This layer is responsible for providing support to the business and application layers. These packages could be used for any project that is solving any sort of business problem. These packages need to have the highest level of reusability, so these packages should not import each other and they should not log. Think of the packages in this layer as being the standard library for the project.

This layer has no other layers.

####Vendor Layer

This layer is responsible for maintaining all of the 3rd party packages that are being used. I believe in vendoring all the code the project needs until it’s not reasonable to do any longer. We will use the go mod vendor command to manage this folder.

####Zarf Layer

This layer is responsible for containing all of the necessary configuration needed to build and deploy the applications for this project. The name Zarf is an amazing word for this layer, since a zarf is a sleeve that wraps around a hot cup (or container) so a person won’t burn their hands. Most of the configuration we need to manage is container based.

This layer has three layers:

**docker**: This is where the docker files live for building the different services.

**k8s**: This is where all the kubernetes configuration lives for the different environments the services will be deployed.

**keys**: This is where a private key is maintained for auth support. A key like this would never live in the project, but to allow the dev environment to run unencumbered, the key is maintained here.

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

####Language Mechanics

* Packaging directly conflicts with how we have been taught to organize source code in other languages.
* In other languages, packaging is a feature that you can choose to use or ignore.
* You can think of packaging as applying the idea of firewalls on a source tree.
* All packages are "first class," and the only hierarchy is what you define in the source tree for your project.
* There needs to be a way to “open” parts of the package to the outside world.
* Two packages can’t cross-import each other. Imports are a one way street. 

####Design Philosophy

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

### Type Systems

Think about any line of code you have ever written. That line of code can only be doing one of three things.

* Allocating memory
* Reading memory
* Writing memory

That’s it. To take this to the next level, what’s being allocated, read, and written is just numbers. All of these reads and writes of numbers cause everything to happen all around the planet.

Now think about any function you have ever written. In the end, that function is doing only one thing, a data transformation. Functions take input, they transform that input, and produce output. The input can come from parameters that are passed in or pulled from inside the function. The output can be returned from the function or passed from inside the function.

Each package represents an API and creates firewalls between the different parts of the project. The public API is represented by functions that are exported from the package. These functions provide data transformations that accept data as input and return data as output. The type system exists to allow the flow of data in and out of the package via the API. Therefore each package needs its own type system for the API it is providing.

####Polymorphism

Polymorphism plays a role in API design and it needs to be understood. This is the definition of polymorphism I use.

“Polymorphism means a piece of code changes its behavior based on the concrete data it’s operating on.”

When designing an API there are two choices. The API can ask for data based on what the data is (concrete type) or based on what the data can do (interface type). When using an interface type, the API can be considered a polymorphic API.

When a method is executed from an interface value, it’s polymorphism because that method call changes its behavior depending on the concrete data stored inside the interface. It can also be called runtime polymorphism because it’s not until runtime that it is known what the behavior will be. Go also supports compile time polymorphism with the introduction of generics.

A generic function is also a polymorphic function. A generic type represents a concrete type that will be known at compile time. The nice thing about a generic type is code gets to be written as if the generic type is a concrete type. This makes code easier to read and avoids the need for the reflect package and API.

As a general rule, don’t design with interfaces, discover them. Start with concrete types and then identify if the function can be polymorphic. This will allow for identifying if the polymorphism should be runtime or compile-time and if runtime, defining the most precise interface (method-set of behavior) as required.

Whatever the choice, the types the API needs to allow the data flow must be defined by the package itself and not outside the package.
