### Description of Change

Added a new API for our icons. The icons are imported as `<MauiImage>`. [`<MauiImage> `trigger resizetizer](https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/image#load-a-local-image) build time, which takes a `svg` and generated native images as `png` and generating all the sizes needed for the different devices . These are reusable both in the platform and virtually in MAUI.

#### Usage
The icon names can be found in the mobile design tokens repository: https://github.com/DIPSAS/DIPS.Mobile.DesignTokens/tree/main/src/tokens/icons

XAML Shared:
```xml
<Image Source="{due:Icons <icon_name>" />
```

C# Shared:
```csharp
image.Source = Icons.GetIcon(<icon_name);
```

C# iOS:
```csharp
var uiImage = UIImage.FromFile(IconName.<icon_name>.ToString());
myUIImageView = uiImage;
```

C# Android:
```csharp
 var androidResource = 
            API.Library.Android.DUI.GetResourceId(Icons.GetIconName(IconName.<icon_name>), "drawable");
myImageView.SetImageResource((int)androidResource);
```

### Turn it off
If you do not use our icons and are worried your app including icons that are not needed, you can turn it off by setting the following property in your `.csproj`:

```xml
<PropertyGroup>
    <DIPSIncludeIcons>False</DIPSIncludeIcons>
</PropertyGroup>
```
