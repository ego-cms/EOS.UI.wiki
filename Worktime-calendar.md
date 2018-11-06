Working week representation in calendar manner.

![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/wiki_WorktimeDroid.gif)

Inherits from RecyclerView/UICollectionView.
## Customization fields
Type | Field | Description | Default value
------------ | ------------ | ------------- | -------------
**[FontStyleItem](../wiki/FontStyleItem)** | **DayFontStyle** | Responsible for day font customization. |
**[FontStyleItem](../wiki/FontStyleItem)** | **TitleFontStyle** | Responsible for title font customization. | 
**[FontStyleItem](../wiki/FontStyleItem)** | **CurrentDayFontStyle** | Responsible for day font customization for current weekday. | 
**WeekStartEnum** | **WeekStart** | Responsible for the first working day. | Sunday
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIFont<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)TypeFace** | **TitleFont** | Responsible for the font of the day title. | ![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)System<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Roboto bold
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **TitleColor** | Responsible for the color of the day title. | #343334
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)float<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)int** | **TitleTextSize** | Responsible for the text size of the day title. | 13
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIFont<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)TypeFace** | **DayTextFont** | Responsible for the text font, which will use for the time labels. | ![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)System<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Roboto bold
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)float<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)int** | **DayTextSize** | Responsible for the size of text, which will use for the time labels. | 11
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **DayTextColor** | Responsible for the color of text, which will use for the time labels. | #777677
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **CurrentDividerColor** | Responsible for the color of title and day dividers. | #EAEAEA
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **CurrentDayBackgroundColor** | Responsible for the background color of the current day. | #3C6DF0
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **CurrentDayTextColor** | Responsible for the text color for the current day. | #FFFFFF
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **DayEvenBackgroundColor** | Responsible for the background color of the even days. | #F6F6F6
**![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/iOS_icon_black.png)UIColor<br/>![](https://rawgithub.com/ego-cms/Resources/master/EOSUI_images/Android_icon.png)Color** | **ColorDividers** | Responsible for the color of the day and title dividers, for the current day. | #EAEAEA
**IEnumerable <WorkTimeCalendarItem\>** | **Items** | Collection with schedule data for every working day. Must contain 7 days only, in other cases, you will see an exception. |
### WorkTimeCalendarItem

**TimeSpan StartTime** - time, when work should begin.

**TimeSpan EndTime** - time, when work should end.

**TimeSpan BreakStartTime** - time, when the break should begin.

**TimeSpan BreakEndTime** - time, when the break should end.

**DayOfWeek WeekDay** - current weekday.

**string ShortWeekDay** - short (2 symbols) name of the current weekday. 

**bool IsDayOff** - set true for not working days.

**bool HasBreak** - indicates about break in a current working day.
## Notes

Fills all possible width.
## Usage
### Android

For customization on Android platform use WorkTime component. There included all customization fields.

Sample for creating WorkTime in .axml markup for Android:
```XML
<EOS.UI.Droid.Components.WorkTime
    android:id="@+id/workTime"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"/>
```
### iOS

For iOS WorktimeCalendar can be added from the .xib/storyboards files or from code behind.

The sample for creating WorktimeCalendar in code behind for IOS:
```C#
var worktimeCalendar = new WorkTimeCalendarCollection(new CoreGraphics.CGRect(0, 0, UIScreen.MainScreen.Bounds.Width, 320));
var dataSource = CreateSchedule();
var _source = (WorkTimeCalendarCollectionSource)worktimeCalendar.Source;
_source.CalendarModel.Items = dataSource;
worktimeCalendar.Source = _source;
View.AddSubview(worktimeCalendar);
```

For work simplifying of WorkTimeCalendar customization, you can find WorkTimeCalendarModel class in the EOS.UI.iOS/Models namespace. This class includes all customization fields and inherits  IEOSThemeControl. You should use this class for any customization. Also, you can find WorkTimeCalendarCollectionSource it's our own collection source which adapted for using WorkTimeCalendarModel. WorkTimeCalendarCollectionSource contains WorkTimeCalendarModel in CalendarModel Field.