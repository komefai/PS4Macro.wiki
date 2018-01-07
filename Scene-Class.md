**Scene** is the base class for all scenes.

# Syntax

```csharp
public abstract class Scene
```

# Abstract Properties

You should override these properties.

---

### Name

```
abstract public string Name { get; }
```

Name of the scene.

---

# Abstract Methods

You should override these methods.

---

### Match

```csharp
abstract public bool Match(ScriptBase script);
```

Test a condition to match this scene.

---

### OnMatched

```csharp
abstract public void OnMatched(ScriptBase script);
```

Called when the scene is matched.

---

# Static Methods

---

### Search

```csharp
public static Scene Search(ScriptBase script)
```

Sort by search priority (frequent scenes first).

---

### CreateID

```csharp
public static string CreateID(Scene instance, string name)
```

Create a unique ID for a scene. Format: $"{instance.Name}_{name}"

---