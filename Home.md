### 1. **[Notice](#notice)** > There is a small bug in **`phpBB 3.2.2`** with **`PHP 7.2+`**.

# Date Topic Starter Template
[ ![Date Topic Starter](https://user-images.githubusercontent.com/15745936/41604816-62883934-73e0-11e8-826a-b9c0c8b2eeb8.png) ](https://camo.githubusercontent.com/b87f04c078356430672c8c13b66f1adcb3635431/68747470733a2f2f7777772e706870626273747564696f2e636f6d2f696d616765732f647473742f647473745f76696577746f706963322e706e67)

An extension for [phpBB](https://www.phpbb.com "phpBB Forum Software") Forum Software package.
The all-in-one extension for an ***events*** board!
```php
@copyright "2018, phpBB Studio, https://www.phpbbstudio.com - https://github.com/phpBB-Studio"
@license "GNU General Public License, version 2 (GPL-2.0-only)"
```

## Notice<a id="notice"></a>
> ***
> :warning: **NOTICE** :warning: <br>
> There is a small bug in **`phpBB 3.2.2`** with **`PHP 7.2+`**.<br>
When sending a pm to a user that has e-mail notification enabled for receiving a pm.<br>
It will throw a **`[phpBB Debug] PHP Warning`**.
> ```python
> [phpBB Debug] PHP Warning: in file includes/functions_messenger.php on line 506: count(): Parameter must be an array or an object that implements Countable.
> ```
> This will be fixed in **`phpBB 3.2.3`** *(`3.2.3-rc1`)*<br>
> ***Reference:***
> - https://tracker.phpbb.com/browse/PHPBB3-15507?jql=text%20~%20%227.2%22
> - https://github.com/phpbb/phpbb/commit/1e1097f06f8a79bc2e617d248275d0c2b8808064 
> ***

If you are running a board that is using events, in any way what so ever, this the extension for you. This extension provides all you will need for a successful events forum. Let your users become hosts and organise their very own events. All sorts of details can be filled in, such as location(s), date, host, age range and much more.

Once there are a few events created on your board, users can use filters to find an event they are interested in. If they have found one, they can send in an application to the host of the event. Apply, cancel, withdraw. The possibilites are unlimited.

Filters, notifications, private messages, automated post replies. This extension has got it all and provides endless possibilities. This extensions helps you create an exceptional event everytime.

**Event Flowchart**
1. ***Administrator*** enables event creation on a per-forum basis.
2. ***Administrator*** assigns permissions to groups & users who can create events.
3. ***Host*** creates an event, filling out all sorts of information and settings.
4. ***User*** finds an event using the provided filters.
5. ***User*** applies for an event, providing a reason why (s)he should be accepted.
6. ***Private message*** is sent to host *(possibly in their board language)*.
7. ***Host*** accepts or denies the user *(through a quick AJAX dialog)*.
8. ***Reply*** containing the reason is posted to the event if the user gets accepted.
9. ***Board notification*** is sent to the user informing him/her of the acceptance/denial.

## Wiki overview
- [**[ADMIN] ACP Settings**](https://github.com/phpBB-Studio/DateTopicStarterTemplate/wiki/%5BADMIN%5D-ACP-Settings)
- [**[HOST] Creating an event**](https://github.com/phpBB-Studio/DateTopicStarterTemplate/wiki/%5BHOST%5D-Creating-an-event)
- [**[HOST] Managing an event**](https://github.com/phpBB-Studio/DateTopicStarterTemplate/wiki/%5BHOST%5D-Managing-an-event)
- [**[USER] (Un)attend an event**](https://github.com/phpBB-Studio/DateTopicStarterTemplate/wiki/%5BUSER%5D-(Un)attend-an-event)
- [**[USER] Finding an event**](https://github.com/phpBB-Studio/DateTopicStarterTemplate/wiki/%5BUSER%5D-Finding-an-event)



