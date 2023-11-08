# Entry
An `Entry` allows you to enter a single line of text. We have derived from MAUI's implementation of `Entry`: https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/entry.

## Usage
Here we place an Entry with no borders and also all the text will be focused upon focusing the `Entry`.
```xml
<dui:Entry Placeholder="Input text"
           HasBorder="False"
           ShouldSelectAllTextOnFocused="True" />
```

# Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/TextFields/Entry.Properties.cs) to further customize and use it.