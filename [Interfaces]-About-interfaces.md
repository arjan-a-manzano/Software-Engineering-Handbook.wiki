# Interfaces

> [!TIP]
> Interface: _"Here's a list of functions. I don't care what class you are, just implement the actual code inside those functions."_

> [!TIP]
> Interfaces : What :: Class : How

***

Interfaces...
* have no specific implementation of the functions (behaviors). That is up to the external class to fill in.
* tell what the class is capable of (`ISaveable`, `IUpdateable`, etc.). Think of them as distinct characteristics.
* outline the behaviors (functions) of an object.
* are contracts—obligations (function signatures) to be fulfilled.
  * A class declaring an interface MUST implement that interface's list of functions.
    * Reason: for the class to truly say that they are capable of the interface's characteristic.
* are useful for avoiding hardcoded external components.
  * (In the context of different systems interacting with one another)
  * See [Achieving Loose coupling](https://github.com/arjan-a-manzano/Software-Engineering-Handbook/wiki/%5BInterfaces%5D-Achieving-Loose-coupling-(Dependency-Inversion-Principle)).

## Example

**Interface**
```cs
// THE CONTRACT: Anyone who wants to be a "Save System" MUST have a SaveProgress method.
public interface ISaveSystem 
{
    void SaveProgress(int currentLevel, int score);
}
```

**External Class**
```cs
// THE WORKER: Claims to follow the ISaveSystem contract
public class LocalDiskSave : ISaveSystem 
{
    // The compiler ENFORCES this. If you delete this method, or change it to 
    // SaveProgress(int level), the code will immediately break with a red error.
    public void SaveProgress(int currentLevel, int score) 
    {
        // Code to write to a local JSON file goes here...
    }
}
```

*🤖* *| AI-generated example*
