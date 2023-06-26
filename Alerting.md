# System Message
A system message is a message that is displayed at the top of the screen.

## Inspiration
[Android Developer - Toast](https://developer.android.com/guide/topics/ui/notifiers/toasts)

## Configuration
A system message can be configured when calling the function to display the system message, with the [`ISystemMessageConfigurator`](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Alerting/SystemMessage/ISystemMessageConfigurator.cs) interface.

## Usage
In the following example a system message with the text: "A system message" and a duration of 2 seconds is displayed.

```csharp
SystemMessageService.Display(config =>
        {
            config.Text = "A system message";
            config.Duration = 2000;
        });
```

# Dialogs
Dialogs presents critical information that users needs right away. There are three different dialogs: 
* _Regular_. A dialog with a title, description and a single button.
* _Confirmation_. A dialog with a title, description, a cancel button and a confirmation button.
* _Destructive_. A dialog with a title, description, a cancel button and a destructive button.

## Inspiration
[Material Design 2 - Dialogs](https://developer.android.com/guide/topics/ui/notifiers/toasts)

[iOS Developer - Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts)

## Usage
In the following example a _Regular_ dialog is presented with title, description and action title set. The function will return a `DialogAction` that either tells the system that the user cancelled the dialog or tapped the action button.

```csharp
 var result = await DialogService.ShowMessage("Title", 
                "Description", 
                "OK");
```

## API
Inspect the [DialogService class](https://github.com/DIPSAS/DIPS.Mobile.UI/blob/main/src/library/DIPS.Mobile.UI/Components/Alerting/Dialog/DialogService.cs) to examine how it is used.
