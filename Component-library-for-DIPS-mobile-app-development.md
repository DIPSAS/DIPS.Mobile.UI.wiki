> This page is work in progress and the content can change

# DIPS.Mobile.UI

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
# Colors
All the colors available are exported from our Design System and transformed for you to use from [DIPS.Mobile.DesignTokens](https://github.com/DIPSAS/DIPS.Mobile.DesignTokens) repository. The colors are available for you to use in both .NET Standard, Xamarin Android and Xamarin iOS projects.

> By default, all the components from this component library will have the default color from our design system, but if you need to override them there should be a way for you to do that for each component.

## .NET Standard
### XAML
Colors are available in `Colors.xaml` by using `Colors` markup extension for your UI elements:
```xaml
<Label BackgroundColor="{dui:Colors <designsystem-color-name>}" /> 
```
### Code
If you need to access them by code, you can do the following:
```csharp
Colors.GetColor(ColorName.<designsystem-color-name>)
```

## Android
### XML
To use the colors in a Android xml file:
```xml
<TextView
        android:background="@color/color_primary_light_primary_100"
        android:text="Hello World!" />
```
> This will look broken for you in the IDE, but once the app is built it will work.
### Code
To transform the color to a `AColor` you can use the following method:
```csharp
Colors.GetColor(ColorName.color_primary_light_primary_100).ToAndroid();
```
## iOS
### Code
To transform the color to a `UIColor` you can use the following method:
```csharp
Colors.GetColor(ColorName.<designsystem-color-name>).ToUIColor();
```