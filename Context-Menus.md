A context menu is a pop-up menu that provides shortcuts for actions related to the tapped item.

# Inspiration
- Android: [Menus](https://developer.android.com/develop/ui/views/components/menus)
- iOS: [Context menus](https://developer.apple.com/design/human-interface-guidelines/context-menus)

# Usage
A context menu can be attached to any `Element`. In this example a context menu is attached to a `Button` with one `ContextMenuItem`. The `ItemClickedCommand` is bound to a `Command`, thus, when any item is tapped, the `Command` will be executed. 
```xml
 <dui:Button Text="Open context menu">
    <dui:ContextMenuEffect.Menu>
        <dui:ContextMenu ItemClickedCommand="{Binding ItemClickedCommand}">
            <dui:ContextMenuItem Title="Tap me" />
        </dui:ContextMenu>
    </dui:ContextMenuEffect.Menu> 
</dui:Button>
```

# Modes
There are two context menu-modes:
- Pressed (default)
- LongPressed

## Pressed
This mode requires people to tap to show a context menu.

```xml
 <dui:Button Text="Open context menu" dui:ContextMenuEffect.Mode="Pressed">
    <dui:ContextMenuEffect.Menu>
        ...
    </dui:ContextMenuEffect.Menu> 
</dui:Button>
```

## LongPressed 
This mode requires people to long-tap the `Element` to show the context menu.

> On iOS a "preview" of the `Element` will be displayed.

```xml
 <dui:Button Text="Open context menu" dui:ContextMenuEffect.Mode="LongPressed">
    <dui:ContextMenuEffect.Menu>
        ...
    </dui:ContextMenuEffect.Menu> 
</dui:Button>
```

# Global Callbacks
Click events on `ContextMenuItem`s can be subscribed to inside `UseDIPSUI()` in `MauiProgram.cs`:

```csharp
...
var builder = MauiApp.CreateBuilder();
builder
    .UseMauiApp<App>()
    .UseDIPSUI(options =>
    {
       options.SetContextMenuItemClickedCallback(OnContextMenuItemClicked);
    });
...

private static void OnContextMenuItemClicked(ContextMenuItem item)
{
    Console.WriteLine($"Clicked context menu item with title {item.Title}!");
}
...
```

# Known Limitations
- Context menus can not be attached to `ToolbarItems`.

# Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/ContextMenus/ContextMenu.Properties.cs) to further customize and use it.