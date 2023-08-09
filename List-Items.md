![image](https://github.com/DIPSAS/DIPS.Mobile.UI/assets/2527084/7f83d0df-e968-44ca-8661-9f2dbb031d4a)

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

> Every visual element inside the container is optional.

## Usage
In this example, the `ListItem` contains an `ItemPicker`. The `ItemPicker` will be the items `InlineContent` in this case.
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

## Properties
Inspect the [ListItem properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/ListItems/ListItem.Properties.cs) to further customise and use it.

# Extensions
## NavigationListItem
`NavigationListItem` is derived from `ListItem`, and the purpose of the component is for people to interact with it to navigate out of the current context. 

### Usage
```xml
  <dui:NavigationListItem Title="Navigate"
                          Command="{Binding NavigationCommand}" />
```

### Properties
Inspect the [NavigationListItem properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/ListItems/NavigationListItem.cs) to further customise and use it.
