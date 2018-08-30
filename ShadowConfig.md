Entity which defines shadow parameters. Includes color, offset, blur, spread.
## Fields

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color Color** - shadow's color.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)CGPoint 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Point Offset** - x and y offset for shadow.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)nfloat 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)int Blur** - shadow's blur radius.

**int Spread** - shadow's spread. Doesn't use at the moment.
## Usage
### iOS

When Shadow config is set for the control, it's alter UIView shadow layer. Under the hood it works like this:
```C#
Layer.ShadowColor = config.Color.CGColor;
Layer.ShadowOffset = new CGSize(config.Offset);
Layer.ShadowRadius = config.Blur / 2;
Layer.ShadowOpacity = 1.0f;
```
### Android

For simple button, shadow config alters only elevation property. For FabProgress there is custom shadow drawable which paints shadow layer.