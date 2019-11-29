
## Principles, Best Practiced 
### **DRY**: Don'T repeat yourself
### SRP: single responsibility principle
A class should have only one reason to change. 
This principle is about people (actor).
Gather together the things that change for the same reason. Separate those things that change for different reasons. (cohesion & coupling)

### OCP: open/close ptinciple
 "software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification"
* Abstraction is the Key
* Strategic Closure
* Using Abstraction to Gain Explicit Closure
* Using a “Data Driven” Approach to Achieve Closure
* No Global Variables -- Ever

### LSP: liskov substitution principle
* Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program.
* Design by Contract

### ISP: interface segregation principle
* Many client-specific interfaces are better than one general-purpose interface.
* no client should be forced to depend on methods it does not use.
* Separation through Delegation

### DIP: dependency inversion principle
* One should "depend upon abstractions, [not] concretions."
* High-level modules should not depend on low-level modules. Both should depend on abstractions (e.g. interfaces).
* Abstractions should not depend on details. Details (concrete implementations) should depend on abstractions.


* code=detailed spec. Such a spec is code.
* Leave the campground cleaner than you found it. Continuous improvement.
* Easy to read/understand, clarity

## Clean Code
### Meaningful Names
* use intention-revealing name
* avoid disinformation
* make meaningful distinction
* use pronounceable names
* use searchable names
* avoid encoding
* no member prefix
* avoid mental mapping
* class names - noun
* method names - verb
* don'T be cute
* pick one word per concept
* don'T pun
* use solution domain names
* use problem domain names
* add meaningful context
* don't add gratuitous context
### Functions
* small
* indent level 1/2, no nested structure
* do one thing. Sections within fuctions signal multi things.
* one level of abstraction per function
* the stepdown rule


## Terms
* **Paradigm**: a style or approach to programming
* **Design Pattern**: tried and tested solution to common cases.
* **Higher-order function**: takes a function as an argument, or return a function.
* **Principles** are ways of thinking, **patterns** are common ways to solve problems. Coding patterns may be seen as missing programming language features.

## Library vs Framework 
* The key difference is "Inversion of Comtrol". When you call a method from a **library**, you are in control. But with a **framework**, the control is inverted: the framework calls you.
* Both of them defined API, which is used for programmers to use. To put those together, we can think of a library as a certain function of an application, a framework as the skeleton of the application, and an API is connector to put those together. A typical development process normally starts with a framework, and fill out functions defined in libraries through API.
* **Toolkit** is a collocation of libraries.

## References
* Style guide: http://google.github.io/styleguide/
* http://manifesto.softwarecraftsmanship.org/
