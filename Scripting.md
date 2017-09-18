### Contents
1. [Setup Project](#setup)

<a name="setup"></a>
### Setup Project

Create a Class Library project in Visual Studio and add references to `PS4MacroAPI.dll`. You also need to add references to `System.Drawing` if you plan to use the included image processing libraries, and references to `System.Windows.Forms` if your script will include a UI. The main class will be entry point which needs to be a subclass of ScriptBase in order to be detected by PS4 Macro.

Use the following template to get started.

##### Bare-bone script example

```csharp
using PS4MacroAPI;

public class Script : ScriptBase
{
    /* Constructor */
    public Script()
    {
        Config.Name = "Example Script";
        Config.LoopDelay = 800;
    }

    // Called when the user pressed play
    public override void Start()
    {
        base.Start();
    }

    // Called every interval set by LoopDelay
    public override void Update()
    {
        base.Update();
    }
}
```