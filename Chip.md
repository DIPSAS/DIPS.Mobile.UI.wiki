A `Chip` is a compact element that represents e.g. input, attribute or an action. 

# Inspiration
[Material Design 2 - Chips](https://m2.material.io/components/chips/android#using-chips)

# Remarks
iOS does not have a concept of `Chips`, thus, this is implemented using `UIButton`.

# Usage
In the following example the title of the `Chip` is bound. Furthermore a `Command` is also bound to make something happen when you tap on the `Chip`. 
```xml
<dui:Chip Title="Tap me"
          Command="{Binding Something}" />
```

# Properties
Inspect the [components properties class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Chips/Chip.Properties.cs) to further customize and use it.