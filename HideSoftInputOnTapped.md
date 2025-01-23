We have scratched MAUI's implementation of `HideSoftInputOnTapped`, as it does not work properly for custom controls, and only removes the soft keyboard on Android, not actually removing focus.

# Enabling on Android
It is default enabled on iOS by taking use of our library. However, on Android you have to derive from our `MauiAppCompatActivity`:

```cs
public class MainActivity : DIPS.Mobile.UI.API.Library.MauiAppCompatActivity
{
    
}
```