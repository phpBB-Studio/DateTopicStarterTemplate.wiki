# Creating an event

Creating an event is pretty straight forward.<br>
Creation is only possible in the forums that have the **Date Topic Event Calendar** enabled.<br>
When creating a 'New Topic' within one of those forums, you are prompted with additional fields on the `posting` page.

```js
		If you do NOT want to create an event, but a regular topic: 
		  Leave all "Date Topic Event Calendar" fields empty!
		
		Note: 
		this can be done ONLY in those enabled forums which got
		the option for NOT mandatory fields.
```
![screenshot_9](https://user-images.githubusercontent.com/480857/41688707-79741a92-74ed-11e8-932d-03e6d0d82417.png)

Now let's go over the input fields in the **Date Topic Event Calendar *Creator***:
- **Event Location** *(preset)*<br>
*You can choose a location from a drop-down list defined by an Administrator.*
- **Event Location** *(custom)*<br>
*You can fill in a location of your own liking.*
- **Event Host**<br>
*You can fill in the host for the event.<br>
This will default to the username of the user creating the topic.*
- **Event Date**<br>
*You can choose a date for when the event is taking place using the provided date-picker (JQuery).<br>
Pressing the* 🔄 *button next to it, will reset the date.*
- **Event Type**<br>
*You can choose a type from a drop-down list of forums that have **Date Topic Event Calendar** enabled.*
- **Minimum age**<br>
*You can fill in the minimum age for attending this event.<br>*
:warning: *Leave at `0` for **no** minimum age restriction.*
- **Maximum age**<br>
*You can fill in the maximum age for attending this event.<br>*
:warning: *Leave at `0` for **no** maximum age restriction.*
- **Number of participants**<br>
*You can fill in the maximum participants for this event.<br>*
:warning: *Leave at `0` for **unlimited** participants.*


```js 
		The host is NOT automatically attending an event.
```  

![ACP Settings](https://phpbbstudio.com/images/dtst/creatingevent.png)