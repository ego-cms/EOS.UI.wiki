Button with no background.

![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/wiki_GhostButtonDroid.gif)

GhostButton inherits from AppCompatButton/UIButton.
## Customization fields

Type | Field | Description | Default value
------------ | ------------ | ------------- | -------------
**[FontStyleItem](../wiki/FontStyleItem)** | **FontStyle** | Responsible for font customization for enabled button state. |
![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)**UIFont<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Typeface** | ![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)**Font<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Typeface** | Responsible for button's title font. | ![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)System<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Roboto bold
**float** | **LetterSpacing** | Responsible for buttons title letters spacing. | -0.0046f
**float** | **TextSize** | Responsible for buttons title text size. | 13
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **TextColor** | Responsible for buttons title text color in normal state. | #3C6DF0 
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **DisabledTextColor** | Responsible for buttons title text color in disabled state. | #C0BFC0
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **RippleColor** | Responsible for button's ripple color. | #293C6DF0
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