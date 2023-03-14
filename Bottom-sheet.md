# Description
Bottom sheet is a component designed for you to display content anchored to the bottom of your page for people to use.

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

# Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/BottomSheets/BottomSheet.Properties.cs) to further customise and use it.