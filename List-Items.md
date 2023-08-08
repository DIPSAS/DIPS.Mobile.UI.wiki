# ListItem
![image](https://github.com/DIPSAS/DIPS.Mobile.UI/assets/2527084/3fbfb8e2-b7f0-488e-a524-0597ce9e910c)

List item is a component designed to be used in a vertical list. It contains the following visual elements:
1. **Container**
    - The container that holds the view elements.
2. **Icon**
    - The icon for the list item.
3. **Title**
    - The title of the list item.
4. **Subtitle**
    - The sub title of the list item.
5. **Inline Content**
    - A container that holds the content that resides in line with the title and the subtitle.
6. **Underlying Content**
    - A container that holds the content that resides below the title and the subtitle.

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