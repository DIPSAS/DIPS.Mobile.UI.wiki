An date picker should be used by you to let people pick a date. The date picker is an in-line button with a title that people tap to start picking the date. When a date is picked, the date will be displayed as a part of the in-line button.

# Inspiration
- Android: [Material Design 2 - Date Pickers](https://m2.material.io/components/date-pickers/android#using-date-pickers)
- iOS: [Pickers - Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/components/selection-and-input/pickers/)
# Usage

```xml
<dui:DatePicker Title="Birthday"
                Description="Please select a birthday"
                SelectedDate="{Binding SelectedBirthday}"/>
```

# Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Pickers/DatePicker.Properties.cs) to further customise and use it.