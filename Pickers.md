A `Picker` is a component where you can select something. We have several different Pickers in our library, which are found below.

# Item Picker
An item picker should be used by you to let people pick an item from a list of items. The item picker is an in-line button with a title that people tap to start picking from the items. When an item is picked, the item will be displayed as a part of the in-line button. 

## Usage
In the following example, the item picker is populated by a list of `Person` named `People` , where `Person` have a a property `DisplayName` to be used for people to see when picking the item from the item picker.

```xml
 <dui:ItemPicker Title="Person"
                 Mode="BottomSheet"
                 ItemsSource="{Binding People}"
                 SelectedItem="{Binding PickedPerson}"
                 ItemDisplayProperty="DisplayName"/>
```

## UX Considerations
You should select a proper `Mode` for the item picker depending on the size of each item and the length of the items to pick from. `ContextMenu` mode is preferred if the number of items are short and the length of each item to display is short, otherwise `BottomSheet` is preferred. 

## Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Pickers/ItemPicker/ItemPicker.Properties.cs) to further customise and use it.

<br />

# Date/Time Pickers
There are three types of date/time pickers:
- [DatePicker](#date-picker)
- [TimePicker](#time-picker)
- [DateAndTimePicker](#dateandtimepicker)

## Inspiration
- Android: [Material Design 2 - Date Pickers](https://m2.material.io/components/date-pickers/android#using-date-pickers) & [Material Design 2 - Time Pickers](https://m2.material.io/components/time-pickers)
- iOS: [Pickers - Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/components/selection-and-input/pickers/)

<br />

## Date Picker
A date picker should be used by you to let people pick a date. The date picker is an in-line button with a title that people tap to start picking the date. When a date is picked, the date will be displayed as a part of the in-line button.

### Usage
```xml
<dui:DatePicker SelectedDate="{Binding SelectedBirthday}"/>
```

### Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Pickers/DatePicker/DatePicker.Properties.cs) to further customise and use it.

<br />

## HorizontaInlineDatePicker
If you need to display a horizontal line that people can swipe to select dates, you can use the `HorizontalInlineDatePicker`. People can tap the selected date to get a native `DatePicker` to select the date from.

### Usage
```xml
<dui:HorizontaInlineDatePicker SelectedDate="{Binding SelectedBirthday}"/>
```

### Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Pickers/DatePicker/HorizontalInLine/HorizontalInlineDatePicker.Properties.cs) to further customise and use it.

## Time Picker
A `TimePicker` should be used by you to let people pick a time. The `TimePicker` is an in-line button with a title that people tap to start picking the time. When a time is picked, the time will be displayed as part of the in-line button.

### Usage
```xml
<dui:DateAndTimePicker SelectedTime="{Binding SelectedGroceryShopping}" />
```

### Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Pickers/TimePicker/TimePicker.Properties.cs) to further customize and use it.

<br />

## DateAndTime Picker
A `DateAndTimePicker` should be used by you to let people pick both a date -and time. The `DateAndTimePicker` is two in-line buttons with a title that people tap to start picking the date or time. When date is picked, the date or time will be displayed as part of the in-line button.

### Usage
```xml
<dui:DateAndTimePicker SelectedDateTime="{Binding SelectedDeadline}"/>
```

### Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Pickers/DateAndTimePicker/DateAndTimePicker.Properties.cs) to further customize and use it.