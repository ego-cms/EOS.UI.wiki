Working week representation in calendar manner.

![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/wiki_WorktimeDroid.gif)

Inherits from RecyclerView/UICollectionView.
## Customization fields

**[FontStyleItem](../wiki/FontStyleItem) DayFontStyle** - responsible for day font customization.

**[FontStyleItem](../wiki/FontStyleItem) TitleFontStyle** - responsible for title font customization.

**[FontStyleItem](../wiki/FontStyleItem) CurrentDayFontStyle** - responsible for day font customization for current weekday.

**DayOfWeek WeekStart** - responsible for the first working day.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIFont 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)TypeFace TitleFont** - responsible for the font of the day title.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor 
![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color TitleColor** - responsible for the color of the day title.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)float ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)int TitleTextSize** - responsible for the text size of the day title.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIFont ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)TypeFace DayTextFont** - responsible for the text font, which will use for the time labels.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)float ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)int DayTextSize** - responsible for the size of text, which will use for the time labels.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color DayTextColor** - responsible for the color of text, which will use for the time labels.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color CurrentDividerColor** - responsible for the color of text, which will use for the time labels.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color CurrentDayBackgroundColor** - responsible for the background color of the current day.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color CurrentDayTextColor** - responsible for the text color for the current day.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color DayEvenBackgroundColor** - responsible for the background color of the even days.

**![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/iOS_icon_black.png)UIColor ![](https://github.com/ego-cms/Resources/blob/master/EOSUI_images/Android_icon.png)Color ColorDividers** - responsible for the color of the day and title dividers, for the current day.

**IEnumerable<WorkTimeCalendarItem> Items** - collection with schedule data for every working day. Must contain 7 days only, in other cases, you will see an exception.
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

For work simplifying of WorkTimeCalendar customization, you can find WorkTimeCalendarModel class in the EOS.UI.iOS/Models namespace. This class includes all customization fields and inherits  IEOSThemeControl. You should use this class for any customization. Also, you can find WorkTimeCalendarCollectionSource it's our own collection source which adapted for using WorkTimeCalendarModel. WorkTimeCalendarCollectionSource contains WorkTimeCalendarModel in CalendarModel Field.

The sample for creating WorkTimeCalendar in code behind for IOS:
```C#
var workTimeCollection = new WorkTimeCalendarCollection();
//any customization for UICollectionView
var source = new WorkTimeCalendarCollectionSource(workTimeCollection);
source.CalendarModel.Items = dataSource; //your collection of WorkTimeCalendarItem
source.CalendarModel.DayTextSize = 25;
source.CalendarModel.TitleTextSize = 35;
source.CalendarModel.DayTextColor = UIColor.Blue;
source.CalendarModel.TitleColor = UIColor.Green;
source.CalendarModel.CurrentDayBackgroundColor = UIColor.Yellow;
```