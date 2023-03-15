Bottom sheet is a component designed for you to display content anchored to the bottom of your page for people to use. This is considered a modal, a mode that people go to but still maintain focus to the context they are in.

# Inspiration
- Android: [Material Design 2 Bottom Sheets](https://m2.material.io/components/sheets-bottom)
- iOS: [Sheets - Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/components/presentation/sheets/)

# Usage

Create your bottom sheet by creating a XAML class that derives from `dui:BottomSheet`.
```xml
<dui:BottomSheet xmlns="http://xamarin.com/schemas/2014/forms"
                 xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
                 xmlns:dui="http://dips.com/mobile.ui"
                 x:Class="<MyNameSpace>.MyBottomSheet"
                 ....
                 >
    <!-- Content of bottom sheet goes here -->
</dui:BottomSheet>

```

Open the bottom sheet using C#:
```csharp
await BottomSheetService.Current.OpenBottomSheet(new MyBottomSheet());
```

Or by XAML:
```xml
<dui:Button Text="Open my bottom sheet"
            Command="{dui:OpenBottomSheetCommand {x:Type sheets: MyBottomSheet}}" />
```

# UX Considerations
The bottom sheet will by default be sized to half the screen and for people to drag the bottom sheet down to close it or up to expand it. Use [ShouldFitToContent](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/034cb92c7ad339accc7b775309876be266cc83d9/src/library/DIPS.Mobile.UI/Components/BottomSheets/BottomSheet.Properties.cs#L41) to force the bottom sheet size to the size of the content of the bottom sheet. Be aware that people can not drag the bottom sheet up to expand it when this is activated.

# Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/BottomSheets/BottomSheet.Properties.cs) to further customise and use it.