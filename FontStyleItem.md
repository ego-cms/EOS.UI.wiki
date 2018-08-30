Entity which defines font parameters. Includes font, color, size, letter spacing, line height.
## Fields

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)**UIFont Font** - font style's font.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)**Typeface Typeface** - font style's font.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color Color** - font style's color.

**float Size** - font style's size.

**float LetterSpacing** - font style's letter spacing

**float LineHeight** - font style's line height.
## Usage

Under the hood Font style set native fields of text, buttons, etc.
### Android

Implementation looks like:
```C#
base.Typeface = FontStyle.Typeface;
base.TextSize = FontStyle.Size;
base.SetTextColor(FontStyle.Color);
base.LetterSpacing = FontStyle.LetterSpacing;
```
### iOS

Implementation looks like:
```C#
base.Font = this.Font.WithSize(TextSize);
this.SetTextSize(TextSize);
base.TextColor = this.TextColor;
this.SetLetterSpacing(LetterSpacing);
```

SetTextSize and SetLetterSpacing set AttributedString with FontSize and KerningAdjustment.