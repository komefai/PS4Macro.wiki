### Contents
1. [Setup Project](#setup-project)
2. [Basic Structure](#basic-structure)
3. [Tutorial Video](#tutorial-video)

<a name="setup-project"></a>
### Setup Project

Create a Class Library project in Visual Studio and add references to `PS4MacroAPI.dll`. You also need to add references to `System.Drawing` if you plan to use the included image processing libraries, and references to `System.Windows.Forms` if your script will include a UI. The main class will be entry point which needs to be a subclass of ScriptBase in order to be detected by PS4 Macro.

Use the following template to get started.

#### Bare-bone script example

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
<a name="basic-structure"></a>
### Basic Structure

<a name="tutorial-video"></a>
### Tutorial Video

[![Introduction to Scripting in PS4 Macro](https://img.youtube.com/vi/daCb97rbimA/0.jpg)](https://youtu.be/daCb97rbimA "How To Create A PS4 Bot In C# - Part 3 | Scripting in PS4 Macro")