Input represents customizible text input field, underline and icon.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/wiki_InputDroid.gif)

Inherited from AppCompatEditText/UITextField
## Customization fields

**[FontStyleItem](../wiki/FontStyleItem) FontStyle** - this property responsible for font customization for enabled input state.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)**UIFont Font** - responsible for text font.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)**Typeface Typeface** - responsible for text font.

**float LetterSpacing** – is a new property for IOS platform and overridden for Android platform. It is responsible for input text letters spacing. 

**float TextSize** - is a new property for IOS platform and overridden for Android platform. It is responsible for input text size.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color TextColor** - is a new property for Android platform and overridden for iOS platform. It is responsible for input text color in normal state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color TextColorDisabled** - responsible for input text color in disabled state.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)**UIColor PlaceholderColor** - responsible for input field hint text color in normal state.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)**Color HintTextColor** - responsible for input field hint text color in normal state.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)**UIColor PlaceholderColorDisabled** - responsible for input field hint text color in disabled state.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)**Color HintTextColorDisabled** - responsible for input field hint text color in disabled state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color FocusedColor** - responsible for underline color in focused state and for icon's color for LeftImage property.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color DisabledColor** - responsible for underline color in disabled state and for icon's color for LeftImage property.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color NormalUnderlineColor** - responsible for underline color in normal state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color PopulatedUnderlineColor** - responsible for underline color in populated state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color NormalIconColor** - responsible icon's color for LeftImage property in normal state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color PopulatedIconColor** - responsible icon's color for LeftImage property in populated state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIImage ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Drawable LeftImage** - sets left side image for all states.

bool IsValid -  responsible for invalid state in control, when entered text is not valid. In this case input will change color to red. 
## Input states

* Normal state - when control is unfocused and Text is empty.
* Populated state - when control is unfocused and Text is not empty.
* Invalid state - when validation property IsValid sets false. Changed color for underline and LeftImage  property. This color sets by IEOSTheme and can be changed only with changing the theme.
* Disabled state - when control is disabled.
* Focused state - when control is focused.
## Usage
### Android

For Android platform there are two ways to add Input to the layout: to the axml markup file or to the code behind.

Sample for creating Input in code behind for Android:
```C#
var input = new Input(Context);
input.LayoutParameters = new ViewGroup.LayoutParams(ViewGroup.LayoutParams.WrapContent, ViewGroup.LayoutParams.WrapContent);
input.TextSize = 18;
input.TextColor = Color.White;
input.Hint = "placholder";
input.HintTextColor = Color.LightGray;
input.LeftImageFocused = Context.GetDrawable(Resource.Drawable.FocusedIcon);
input.LeftImageUnfocused = Context.GetDrawable(Resource.Drawable.UnfocusedIcon);
input.LeftImageDisabled = Context.GetDrawable(Resource.Drawable.DisabledIcon);
input.UnderlineColorFocused = Color.Blue;
input.UnderlineColorUnfocused = Color.DimGray;
input.UnderlineColorDisabled = Color.LightGray;
```   

Sample for creating Input in axml markup for Android:
```XML
<EOS.UI.Droid.Controls.Input
    android:id="@+id/inputTop"
    android:layout_width="150dp"
    android:layout_height="wrap_content"
    android:layout_gravity="center"
    android:layout_marginTop="20dp"
    android:hint="Enter text" />
```
Simple way for usage validation is subscribe for TextChanged event of Input control and there implement custom validation logic. For example validation logic for empty text looks next:
```C#
input.TextChanged += (s, e) =>
{
    input.IsValid = !string.IsNullOrEmpty(input.Text);
};
```
**Note:** For customization Font/Typeface you should add file with custom font to resources.
### iOS

For iOS Input can be added from the .xib/storyboards files or from code behind.

Sample for creating Input in code behind for IOS:
```C#
var input = new Input();
input.Frame = new CGRect(0, 0, 150, 56);
input.TextSize = 18;
input.TextColor = UIColor.White;
input.Placeholder = "placholder";
input.PlaceholderColor = UIColor.LightGray;
input.LeftImageFocused = UIImage.FromBundle("FocusedIcon");
input.LeftImageUnfocused = UIImage.FromBundle("UnfocusedIcon");
input.LeftImageDisabled = UIImage.FromBundle("DisabledIcon");
input.UnderlineColorFocused = UIColor.Blue;
input.UnderlineColorUnfocused = UIColor.DarkGray;
input.UnderlineColorDisabled = UIColor.LightGray;
```
For IOS for usage validation simplest way is subscribe for EditChanged event of Input control and there implement custom validation logic. For example validation logic for empty text looks next:
```C#
input.EditChanged += (s, e) =>
{
    input.IsValid = !string.IsNullOrEmpty(input.Text);
};
```