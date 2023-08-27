DIPS delivers a set of animated images that you can use in your app. [The animations are located in the mobile design tokens repository.](https://github.com/DIPSAS/DIPS.Mobile.DesignTokens/tree/main/src/tokens/animations)

#### Usage
The animations are available for you to use together with SKLottieView from [SkiaSharp.Extended.UI.Maui](https://github.com/mono/SkiaSharp.Extended):

XAML Shared:
```xml

<skia:SKLottieView Source= "{dui:Animations saved}"
                                               HeightRequest="{dui:Sizes size_25}"
                                               WidthRequest="{dui:Sizes size_25}"                                   />               
```

### Turn it off
If you do not use our icons and are worried your app including icons that are not needed, you can turn it off by setting the following property in your `.csproj`:

```xml
<PropertyGroup>
    <DIPSIncludeAnimations>False</DIPSIncludeAnimations>
</PropertyGroup>
```
