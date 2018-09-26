Round button which has progress functionality. Doesn't use classic FAB concept, despite it's naming.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/wiki_FabProgressDroid.gif)

FabProgress inherits from AppCompatImageButton/UIButton.
## Customization fields

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIImage ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Drawable Image** - icon, which will be displayed on FabProgress button.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIImage ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Drawable PreloaderImage** - icon, which will be displayed on FabProgress button, after user tapped it.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color BackgroundColor** - is new property for Android platform and overridden property for IOS platform.  Responsible for button's background color in normal state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color DisabledBackgroundColor** - responsible for button's background color in disabled state.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color PressedBackgroundColor** - responsible for button's background color in pressed state.

**[ShadowConfig](../wiki/ShadowConfig) ShadowConfig** - this property responsible for button's shadow configuration.

**bool InProgress** - shows status of the control.
## Notes
For correct displaying, width of control must be equal to its height.
## Usage
### Android

For Android platform there are two ways to add FabProgress to the layout: to the axml markup file or to the code behind.

Sample for creating FabProgress in axml markup for Android:
```XML
<EOS.UI.Droid.Controls.FabProgress
    android:id="@+id/fabProgress"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"/>
```
Sample of customization FabProgress in code behind for Android:
```C#
var fabProgress = new FabProgress(Context);
fabProgress.LayoutParameters = new ViewGroup.LayoutParams(ViewGroup.LayoutParams.WrapContent, ViewGroup.LayoutParams.WrapContent);
fabProgress.BackgroundColor = Color.Orange;
fabProgress.DisabledBackgroundColor = Color.LightGray;
fabProgress.PressedBackgroundColor = Color.Blue;
fabProgress.Image = Resources.GetDrawable(Resource.Drawable.icFabProgress);
fabProgress.PreloaderImage = Resources.GetDrawable(Resource.Drawable.icPreload);
```
### iOS

For iOS FabProgress can be added from the .xib/storyboards files or from code behind.

The sample for creating FabProgress in code behind for IOS:
```C#
var fabProgress = new FabProgress();
fabProgress.Frame = new CGRect(0, 0, 52, 52);
fabProgress.BackgroundColor = UIColor.Orange;
fabProgress.DisabledBackgroundColor = UIColor.LightGray;
fabProgress.PressedBackgroundColor = UIColor.Blue;
fabProgress.Image = UIImage.FromBundle("fabIcon");
fabProgress.PreloaderImage = UIImage.FromBundle("preloaderImage");
```