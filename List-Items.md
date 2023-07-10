A `ListItem` is a customizable container that can be used to e.g. display information or contain [Pickers](Pickers.md).

# Usage
In this example, the `ListItem` contains an `ItemPicker` where the `Title` of the `ListItem` is bound.
```xml
<dui:ListItem Title="Person">
    <dui:ItemPicker Mode="ContextMenu"
                    Placeholder="{x:Static localizedStrings:LocalizedStrings.SelectPerson}"
                    SelectedItem="{Binding SelectedPerson}"
                    ItemsSource="{Binding People}"
                    ItemDisplayProperty="DisplayName">
    </dui:ItemPicker>
</dui:ListItem>
```

## NavigationListItem
We have also created a `NavigationListItem` which is derived from `ListItem`. Its sole purpose is to navigate the user when it's tapped.

### Usage
```xml
  <dui:NavigationListItem Title="Navigate"
                          Command="{Binding TestCommand}" />
```

### Properties
Inspect the [NavigationListItem properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/ListItems/NavigationListItem.cs) to further customise and use it.

Inspect the [ListItem properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/ListItems/ListItem.Properties.cs) to further customise and use it.