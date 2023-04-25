# Builder
In your `MauiProgram.cs`:
```csharp

public static Microsoft.Maui.Hosting.MauiApp CreateMauiApp()
{
    var builder = Microsoft.Maui.Hosting.MauiApp.CreateBuilder();
    builder
        .UseMauiApp<App>()
        .UseDIPSUI()
        ...
}
```

# Platforms
## Android
To get the DIPS Android style (colors and splash screen etc), you will have to modify your `Style` annotation in `MainActivity.cs`:
```csharp
[Activity(Theme = "@style/DIPS.Mobile.UI.Style", MainLauncher = true,
    ConfigurationChanges = ConfigChanges.ScreenSize | ConfigChanges.Orientation | ConfigChanges.UiMode |
                           ConfigChanges.ScreenLayout | ConfigChanges.SmallestScreenSize | ConfigChanges.Density)]
public class MainActivity : MauiAppCompatActivity
{
}
```