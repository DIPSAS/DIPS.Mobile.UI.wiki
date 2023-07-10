# Touch
Adds a visual effect when tapping on any `VisualElement`. Can also be configured to execute the command on _LongPress_ or both.

## Usage
The following example will add a visual effect when tapping on `Border`, and also execute the command.
```xml
<Border dui:Touch.Command="{Binding TestCommand}" />
```

The next example will add a visual effect when longpressing on `Border`, and also execute the command.
```xml
<Border dui:Touch.LongPressCommand="{Binding TestCommand}" />
```