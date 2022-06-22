## Problem being solved

Primarily named and practiced around OOP. Fundamentally an encapsulation, abstraction, and DRY effort. Attempts to solve design problems that arise from complicated object and class instantiation, such as:

🔴 Needing to know the actual "concrete" names of one or more classes

🔴 Needing to establish the state of an object via many setters, sometimes in a specific order

🔴 Needing to retrieve the state of an object via getters, with results that require further work or need to be handled by additional objects — Is this really a creational topic though?

🔴 Refining program design later, and needing to modify all instances of creation and/or object interaction during creation

Creational patterns thus attempt to alleviate "instantiation hell." They encapsulate the work and knowledge that is often required around the `new` keyword.

## Advantages

🟢 Less "hard-coded" way of thinking — can easily override creation methods and classes (may be necessary in unit testing at minimum)

🟢 Can hide complexity surrounding object interaction, and easily change that process across an app

🟢 Focus on behavior over object creation and setup

🟢 Can track/monitor how many objects exist and if needed return an existing one instead of creating something new

## Disadvantages

🔴 Need to re-think program design to accommodate existence of many "creators," which is easier to do in the beginning than halfway through

🔴 For some scenarios this approach may feel "over-engineered"

## Approaches

Two generic approaches are:

⚪ **Object-creational** — Define a creation object dedicated to the work surrounding an object's creation

⚪ **Class-creational** — Subclasses determine creation details (in constructors?)

Will at minimum contain a "creator" object.

## Related concepts

Instantiation by method parameters vs. configuration object vs. minimal construction with setters/getters (modified state) or fluent interface/method-chaining. Note that basic language constructs can impact how much a programmer might start fighting with instantiation.