> [!TIP]
> If the class or function will not interact with external components, do not use interfaces.

> [!TIP]
> Planning the system's overall architecture should help clarify when not to use interfaces. See [No planning, no coding](https://github.com/arjan-a-manzano/Software-Engineering-Handbook/wiki/No-planning,-no-coding)

***

**Read this first: [Achieving Loose coupling](https://github.com/arjan-a-manzano/Software-Engineering-Handbook/wiki/%5BInterfaces%5D-Achieving-Loose-coupling-(Dependency-Inversion-Principle))**
<br>(You'll need the context of "mock data" there)

## For classes that only hold data
* These classes only store data and do not perform actions.
* Remember that interfaces outline behaviors or functions.
* In unit testing, it is overkill to pass mock data via an interface, for the sake of being able to swap behaviors.
  * Directly pass a dummy data class for testing.
  * Interfaces are there for interchangeability of external components, not data classes. 
* *🤖 AI example: `User`, `Product`, `ShoppingCartItem`, `PlayerStats`*

## For utility classes or functions
* Utility classes or functions take inputs, process those without external interactions, and return outputs.
  * Take note of the phrase "without external interactions".
* Utility classes are not external components.
  * So they don't have to benefit from the interchangeability by interfaces.
  * Test utility classes or functions as is without interfaces.
* *🤖 AI Example: Internal `TaxCalculator` module*

## General rule: Abstract later (YAGNI Principle: You Aren't Gonna Need It)
* Implement interfaces (abstraction) only if:
  * you need unit testing for the class or function
  * you need the benefit of interchangeability for external components
* Otherwise, start without interfaces first.
* Avoid premature abstraction.