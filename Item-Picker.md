An item picker can be used by you to let people pick an item from a list of items. You should select a propper `Mode` for the item picker depending on the size of each item and the length of the items to pick from. `ContextMenu` mode is preferred if the number of items are short and the length of each item to display is short, otherwise `BottomSheet` is preferred. 

# Usage
In the following example, the item picker is populated by a list of `Person` named `People` , where `Person` have a a property `DisplayName` to be used for people to see when picking the item from the item picker.

```xml
 <dui:ItemPicker Title="Person"
                 Mode="ContextMenu"
                 ItemsSource="{Binding People}"
                 SelectedItem="{Binding PickedPerson}"
                 ItemDisplayProperty="DisplayName"/>
```

# Properties
https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Pickers/ItemPicker.Properties.cs