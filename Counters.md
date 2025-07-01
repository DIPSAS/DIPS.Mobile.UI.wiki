Counters are simple badge-like components that can be used to display an integer number. Optionally, a secondary counter can be displayed by setting `Mode=Double` or `Mode=Auto`.

```xml
<dui:ListItem Title="Counter">
    <dui:Counter Value="5"
                 SecondaryValue="2"
                 IsSecondaryUrgent="True"/>
</dui:ListItem>
```