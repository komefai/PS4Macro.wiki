**ScriptBase** class provides functionalities for scripting and an entry-point for PS4 Macro

# Syntax

```csharp
public abstract class ScriptBase
```

# Basic Methods

These are the frequently used basic methods that will help you get started with scripting quickly. They can be chained together for convenience.

---

### Press

```csharp
public ScriptBase Press(DualShockState state, int delay = DEFAULT_PRESS_BUTTONS_DELAY)
```

Press/hold button combinations for the specified amount of time.

---

### SetButtons

```csharp
public ScriptBase SetButtons(DualShockState state)
```

Set buttons manually.

---

### ClearButtons

```csharp
public ScriptBase ClearButtons()
```

Reset buttons manually.

---

### Sleep

```csharp
public ScriptBase Sleep(int timeout, int checkInterval = DEFAULT_SLEEP_CHECK_INTERVAL)
```

Wait and block execution for an amount of time.

---

### Suspend

```csharp
public ScriptBase Suspend(int delay)
```

Disable Update() for an amount of time.

---

### PlayMacro

```csharp
public ScriptBase PlayMacro(List<DualShockState> sequence, int suspendDelay = 0)
```
```csharp
public ScriptBase PlayMacro(string path, int suspendDelay = 0)
```

Play a macro.

---

### StopMacro

```csharp
public ScriptBase StopMacro()
```

Stop the playing macro.

---

---

# Advanced Methods

These are methods for advanced scripting.

---

### CaptureFrame

```csharp
public Bitmap CaptureFrame()
```

Take a screenshot of PS4 Remote Play as Bitmap.

### CropFrame

```csharp
public Bitmap CropFrame(Bitmap frame, Rectangle rect)
```
```csharp
public Bitmap CropFrame(Rectangle rect)
```

Crop a Bitmap image.

---

### GetPixel

```csharp
public int GetPixel(Bitmap frame, int x, int y)
```
```csharp
public int GetPixel(int x, int y)
```

Get a pixel color from an image. Returns color as int (eg. WHITE = 0xFFFFFF = 16777215).

---

### MatchTemplate [Pixel]

```csharp
public bool MatchTemplate(Bitmap frame, int x, int y, int color, int tolerance = DEFAULT_PIXEL_TOLERANCE)
```
```csharp
public bool MatchTemplate(int x, int y, int color, int tolerance = DEFAULT_PIXEL_TOLERANCE)
```
```csharp
public bool MatchTemplate(Bitmap frame, PixelMap pixel, int tolerance = DEFAULT_PIXEL_TOLERANCE)
```
```csharp
public bool MatchTemplate(PixelMap pixel, int tolerance = DEFAULT_PIXEL_TOLERANCE)
```

Match a pixel template within an image. Tolerance is how much difference in the RGB space are allowed between the source and the template. For example, 0xFFFFFF (R: 255, G: 255, B: 255) vs 0xFEFFFE (R: 254, G: 255, B: 254) has a difference of 2, so a tolerance of 2 or more will pass the match test.

---

### MatchTemplate [Rectangle]

```csharp
public bool MatchTemplate(Bitmap frame, Rectangle rect, ulong targetHash, double similarity = DEFAULT_RECT_TOLERANCE)
```
```csharp
public bool MatchTemplate(Rectangle rect, ulong targetHash, double similarity = DEFAULT_RECT_TOLERANCE)
```
```csharp
public bool MatchTemplate(Bitmap frame, RectMap rect, double similarity = DEFAULT_RECT_TOLERANCE)
```
```csharp
public bool MatchTemplate(RectMap rect, double similarity = DEFAULT_RECT_TOLERANCE)
```

Match a rectangle template within an image using [Perceptual Hash](https://github.com/jforshee/ImageHashing). Similarity is a scale from 0.00% to 100.00%.