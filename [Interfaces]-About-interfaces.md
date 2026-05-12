# Interfaces

> Interface: _"Here's a list of functions. I don't care what class you are, just implement the actual code inside those functions."_

* Interfaces : What :: Class : How

***

Interfaces...
* have no specific implementation of the functions. That is up to the external class to fill in.
* tell what the class is capable of (`ISaveable`, `IUpdateable`, etc.). Think of them as distinct characteristics.
* outline the behaviors (functions) of an object.
* are contracts—obligations to be fulfilled. A class declaring an interface MUST implement an interface's list of functions. Reason: for the class to truly say that they are capable of the interface's characteristic.
* are useful for avoiding hardcoded external components (in the context of different systems interacting with one another). See [Achieving Loose coupling](https://github.com/arjan-a-manzano/Software-Engineering-Handbook/wiki/%5BInterfaces%5D-Achieving-Loose-coupling-(Dependency-Inversion-Principle))