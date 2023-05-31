An item picker should be used by you to let people pick an item from a list of items. The item picker is an in-line button with a title that people tap to start picking from the items. When an item is picked, the item will be displayed as a part of the in-line button. 


# Usage
In the following example, the item picker is populated by a list of `Person` named `People` , where `Person` have a a property `DisplayName` to be used for people to see when picking the item from the item picker.

```xml
 <dui:ItemPicker Title="Person"
                 Mode="BottomSheet"
                 ItemsSource="{Binding People}"
                 SelectedItem="{Binding PickedPerson}"
                 ItemDisplayProperty="DisplayName"/>
```

# UX Considerations
You should select a propper `Mode` for the item picker depending on the size of each item and the length of the items to pick from. `ContextMenu` mode is preferred if the number of items are short and the length of each item to display is short, otherwise `BottomSheet` is preferred. 

# Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Pickers/ItemPicker/ItemPicker.Properties.cs) to further customise and use it.
