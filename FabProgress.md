Round button which has progress functionality. Doesn't use classic FAB concept, despite it's naming.

![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/wiki_FabProgressDroid.gif)

FabProgress inherits from AppCompatImageButton/UIButton.
## Customization fields

Type | Field | Description | Default value
------------ | ------------ | ------------- | -------------
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIImage<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Drawable** | **Image** | Icon, which will be displayed on FabProgress button. |
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIImage<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Drawable** | **PreloaderImage** | Icon, which will be displayed on FabProgress button, after user tapped it. |
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **BackgroundColor** | Responsible for button's background color in normal state. | #3C6DF0
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **DisabledBackgroundColor** | Responsible for button's background color in disabled state. | #EAEAEA
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **PressedBackgroundColor** | Responsible for button's background color in pressed state. | #3151B7
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **DisabledImageColor** | Responsible for button's icon color in the disabled state. | #C0BFC0
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **EnabledImageColor** | Responsible for button's icon color in the enabled state. | #FFFFFF
**bool** | **InProgress** | Shows status of the control. | false
**[ShadowConfig](../wiki/ShadowConfig)** | **ShadowConfig** | Responsible for button's shadow configuration. |
**string** | **LottieAnimationKey** | Sets resource key for the animation. | false
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)LOTAnimationView** | **LottieAnimation** | Gets a Lottie view, which was set from LottieAnimationKey 
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)LottieDrawable** | **LottieAnimation** | Responsible for lottie animation, including animation which was set by LottieAnimationKey. | 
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