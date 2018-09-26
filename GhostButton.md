Button with no background.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/wiki_GhostButtonDroid.gif)

GhostButton inherits from AppCompatButton/UIButton.
## Customization fields

**[FontStyleItem](../wiki/FontStyleItem) FontStyle** - responsible for font customization for enabled button state.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)**UIFont Font** - responsible for button's title font.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)**Typeface Typeface** - responsible for button's title font.

**float LetterSpacing** – is new property for iOS platform and overridden for Android platform. It is responsible for buttons title letters spacing.

**float TextSize** -  is new property for iOS platform and overridden for Android platform. It is responsible for buttons title text size.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color TextColor** - responsible for buttons title text color in normal state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color DisabledTextColor** - responsible for buttons title text color in disabled state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color RippleColor** - responsible for button's ripple color.
## Notes

* has a ripple effect when you press the button.
* background is always transparent.
* iOS ripple color implementation set 10% alpha for colors with 100% alpha. Android ripple has default implementation, it's set 50% of selected color.

## Usage
### Android

For Android platform, there are two ways to add GhostButton to the layout: to the axml markup file or from the code behind.

Sample for creating GhostButton in code behind for Android:
```C#
var ghostButton = new GhostButton(Context);
ghostButton.LayoutParameters = new ViewGroup.LayoutParams(ViewGroup.LayoutParams.WrapContent, ViewGroup.LayoutParams.WrapContent);
ghostButton.TextSize = 15;
ghostButton.LetterSpacing = 3;
ghostButton.TextColor = Color.Red;
```
Sample for creating GhostButton in axml markup for Android:
```XML
<EOS.UI.Droid.Controls.GhostButton
    android:id="@+id/ghostButton"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Ghost Button" />
```
**Note:** For customization Typeface you should add a file with a custom font to assets.
### iOS

For iOS Ghost button can be added from the .xib/storyboards files or from code behind.

Sample for creating GhostButton in code behind for IOS:
```C#
var ghostButton = new GhostButton();
ghostButton.Frame = new CGRect(0, 0, 88, 28);
ghostButton.FontStyle = new FontStyleItem()
{
    Color = ColorExtension.FromHex(brandPrimaryColor),
    Font = UIFont.SystemFontOfSize(13f, UIFontWeight.Semibold),
    Size = 13f,
    LetterSpacing = -0.6f,
    LineHeight = 15f
}
```