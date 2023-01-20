# Getting started
## Android project
### Style
To get the default app style, make sure to use the `DIPS.Mobile.UI.Style` as your Activity style:
```csharp
[Activity(Label = "...", Icon = "...", Theme = "@style/DIPS.Mobile.UI.Style", ...)]
public class MainActivity : global::Xamarin.Forms.Platform.Android.FormsAppCompatActivity
{
...
```
### Init
Initialise the `DUI` library to make sure custom renderes/effects/behviors is not removed by the linker:
```csharp
protected override void OnCreate(Bundle savedInstanceState)
{
    ...
    DIPS.Mobile.UI.Droid.DUI.Init(); //Initialize DIPS.Mobile.UI
}
```
## iOS project 
### Init
Initialise the `DUI` library to make sure custom renderes/effects/behviors is not removed by the linker:
```csharp
static void Main(string[] args)
{
    ...
    DIPS.Mobile.UI.iOS.DUI.Init(); //Initialize DIPS.Mobile.UI
}
```