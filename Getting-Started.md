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
    }

    public override void Start()
    {
        base.Start();
    }

    public override void Update()
    {
        base.Update();
    }
}
```