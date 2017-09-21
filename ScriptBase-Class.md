# ScriptBase Class

Provides functionalities for scripting and an entry-point for PS4 Macro

## Syntax

```csharp
public abstract class ScriptBase
```

## Methods

### Press

```csharp
public ScriptBase Press(DualShockState state, int delay = DEFAULT_PRESS_BUTTONS_DELAY)
```

Press/hold button combinations for the specified amount of time.

### SetButtons

```csharp
public ScriptBase SetButtons(DualShockState state)
```

Set buttons manually.

### ClearButtons

```csharp
public ScriptBase ClearButtons()
```

Reset buttons manually.