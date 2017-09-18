### Contents
1. [Setup Project](#setup)

<a name="setup"></a>
### Setup Project

Create a Class Library project in Visual Studio and add references to PS4MacroAPI.dll (optionally System.Drawing and System.Windows.Forms).

##### Basic script example

```csharp
public class Script : ScriptBase
{
    /* Constructor */
    public Script()
    {
        Config.Name = "Example Script";
        Config.LoopDelay = 800;
    }

    // Called when user pressed play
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