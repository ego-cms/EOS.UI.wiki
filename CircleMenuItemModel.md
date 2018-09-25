Entity which describes content of [CircleMenu](../wiki/Circle-menu) control.
## Technical description
CircleMenuItemModel has public constructor for both platforms which includes id, icons source and submenu list. In this case user should generate unique id, which will be passed to Clicked event of [CircleMenu](../wiki/Circle-menu).
## Fields
**int Id** - Circle menu item Id. Used for Clicked event of [CircleMenu](../wiki/Circle-menu).

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIImage 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Drawable ImageSource** - image of [CircleMenu](../wiki/Circle-menu) item.

**IEnumerable<CircleMenuItemModel> Children** - sub items of current menu item.

```C#
class CircleMenuItemModel
{
    int Id { get; set; }
    UIImage/Drawable ImageSource{ get; set}
    IEnumerable<CircleMenuItemModel> Children{ get; set}
}
```