# Finding an Event

1. [**Using filters**](#using-filters)
2. [**Auto-refresh on filters**](#auto-refresh-on-filters)
3. [**Viewing participants list**](#viewing-participants-list)

## Using filters
**Filters** will be available on the *`viewforum`* page where the extension is **enabled**.<br>
They are either on the left-hand side or right-hand side, depending on ***admin settings***.
- **Event Type**
  - :pushpin: **`TYPE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; Checkbox
  - :information_source: **`DESCRIPTION`** &nbsp; *Filter events based on their type.*
  - 
  - :warning: **`NOTICE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;*Eventhough **event types** are names of other forums,<br>
 &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp; only events created in this forum with that event type will show up.<br>
 &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp; It will **NOT** import events from that forum name.*
- **Event Location**
  - :pushpin: **`TYPE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; Checkbox
  - :information_source: **`DESCRIPTION`** &nbsp; *Filter events based on their location.*
  - 
  - :warning: **`NOTICE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;*Only **preset** locations are provided in this list.<br> &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp; Filtering on custom locations is **not** possible.*
- **Event Date**
  - :pushpin: **`TYPE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; Selector
  - :information_source: **`DESCRIPTION`** &nbsp; *Filter events based on their date.*
  - 
  - :warning: **`NOTICE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;*Entered dates are **not** included in the filter.<br> &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp; If you wish to reset a date, press the* 🔄 *sign infront of it.* 
- **Age Range**
  - :pushpin: **`TYPE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; Slider
  - :information_source: **`DESCRIPTION`** &nbsp; *Filter events based on their age range.*
  - 
  - :warning: **`NOTICE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;*If you specifically want **no age limit**, set both sliders at `0`.*

- **Nr. of Participants**
  - :pushpin: **`TYPE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; Slider
  - :information_source: **`DESCRIPTION`** &nbsp; *Filter events based on the number of participants allowed.*
  - 
  - :warning: **`NOTICE`** &nbsp;  &nbsp;  &nbsp;  &nbsp;  &nbsp; &nbsp;*If you specifically want **unlimited** participants, set both sliders at `0`.*

![screenshot_1](https://user-images.githubusercontent.com/480857/41623407-f38bc694-7412-11e8-9664-6f6d4b9608f2.png)

## Auto-refresh on filters
When applying a filter (***type, location or (re)setting a date***), the form is automatically submitted.<br>
This does **NOT** work for the sliders, both the ***age range and number of participants***.<br>
These filters you will have to apply manually by pressing **Submit**.<br>
```php
UCP > Board Prefences > 'Edit Global Settings'
```
If you wish to apply all filters manually, and thus not have the form automatically submitted, you will have to change your personal board preferences.

1. Go to your **`User Control Panel`** *(UCP)*.
2. Go to **`Board prefences`**.
3. Go to **`Edit global settings`**.
4. Set **`Date Topic Event Calendar extension`** to **No**.
![screenshot_12](https://user-images.githubusercontent.com/480857/41689129-796669fe-74ef-11e8-98a0-3e1e5b70934d.png)

## Viewing participants list
It is also possible to see who is in anyway involved with an event. If you are in the *`viewtopic`* page of the event you are interested in, you can see all the details at the top. The second to last panel shows the number of participants. Just above the number, you can click on the **`List`** 👮 link to slide down a new panel with all users involved with this event. Clicking on the same link again will hide the panel.

![screenshot_13](https://user-images.githubusercontent.com/480857/41689194-c056c2f0-74ef-11e8-86f5-508b28246ef3.png)

:warning: **NOTE:** You will only see this link *(and panel)* if you have the permission to view it. Permissions are assigned by the administrator. That's the guest's view:

![screenshot_14](https://user-images.githubusercontent.com/480857/41689507-33f15c56-74f1-11e8-94fc-0ec0984b3720.png)
