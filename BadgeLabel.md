It's a label control, that has colored background.

![Badge Label](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/wiki_BadgeDroid.gif)

Inherits from AppCompatTextView/UILabel.
## Customization fields
**[FontStyleItem](../wiki/FontStyleItem) FontStyle** - responsible for font customization.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)**UIFont Font** - is overridden native property, which is responsible for label's text font.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)**Typeface Typeface** - is overridden native property, which is responsible for label's text font.

**float LetterSpacing** – is a new property for IOS platform and overridden for Android platform. It is responsible for label's text letters spacing.

**float TextSize** -  is a new property for IOS platform and overridden for Android platform. It is responsible for label title text size.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)**UIColor TextColor** - overridden property, responsible for label text color.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)**Color TextColor** - respo### nsible for label text color.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)int![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)float CornerRadius** - set corner radius for the background.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor BackgroundColor** - overridden property, responsible for background color of the badge label.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color BackgroundColor** - responsible for background color of the badge label.

## Usage
### Android
For Android platform, there are two ways to add BadgeLabel to the layout: to the axml markup file or from the code behind.

The sample for creating BadgeLabel in code behind for Android:
```C#
var label = new BadgeLabel(this.Context);
label.LayoutParameters = new ViewGroup.LayoutParams(ViewGroup.LayoutParams.WrapContent, ViewGroup.LayoutParams.WrapContent);
label.TextSize = 15;
label.LetterSpacing = 3;
label.CornerRadius = 8;
label.BackgroundColor = Color.Red;
```
The sample for creating BadgeLabel in axml markup for Android:
```XML
<EOS.UI.Droid.Controls.BadgeLabel
    android:id="@+id/badgeLabel"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Badge label" />
```
**Note:** For customization Typeface you should add a file with a custom font to assets.
### iOS
For iOS Badge label can be added from the .xib/storyboards files or from code behind.

The sample for creating BadgeLabel in code behind for IOS:
```C#
var label = new BadgeLabel();
label.Frame = new CGRect(0, 0, 20, 65);
label.TextSize = 15;
label.LetterSpacing = 3;
label.CornerRadius = 8;
label.BackgroundColor = UIColor.Red;
label.FontStyle = new FontStyleItem() {
       Color = ColorExtension.FromHex(brandPrimaryColor),
       Font = UIFont.SystemFontOfSize(13f, UIFontWeight.Semibold),
       Size = 13f,
       LetterSpacing = -0.6f,
       LineHeight = 15f
}
```