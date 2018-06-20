# ACP Settings
1. **[Locations](#locations)**
2. **[Settings](#settings)**
3. **[Private Messages Settings](#pms)**
4. **[Forum Settings](#forums)**
5. **[Permissions](#permissions)**
6. **[Logs](#logs)**

## Locations<a id="locations"></a>
```php
ACP > Extensions > Date Topic Starter Template > Locations
```
![screenshot_8](https://user-images.githubusercontent.com/480857/41688515-b583feea-74ec-11e8-8f94-57424af7776b.png)

In here you can alter the default *(preset)* locations that are available to users creating events *(hosts)*.<br>
When creating an event, the host can choose one of the default locations from a dropdown select box.
Locations are automatically ordered **alphabetically**.

## Settings<a id="settings"></a>
```php
ACP > Extensions > Date Topic Starter Template > Settings
```
![screenshot_7](https://user-images.githubusercontent.com/480857/41688470-85d65cf6-74ec-11e8-9ce4-33fa95ee3e5c.png)

In here you can alter the general settings for this extension. Let's go through them.
* **Opting if locked**<br>*If set to **"Yes"**, users will be able to still opting the event when the topic is locked. If set to **"No"**, the opting is locked, isn't possible to act further till the topic will be re-opened.*
* **Filters Position**<br>*Determines on which side the filters will show up in the `viewforum`-page.<br>Filters can be applied to only show specific events, so it is easier for a user to find that one event (s)he is after.*
* **Use PM Bot**<br>*When a user applies for an event, a private message is send to the host.<br>And when the applicant is accepted by the host, a reply to the event topic is posted with the applicant's reason.<br>Set to **"No"** if you want to use the applicant's name for the PM and reply.<br>Set to **"Yes"** if you want to use an appointed user to make the PM and reply.*
* **PMs Bot**<br>*The appointed user to make the forementioned PM and reply*.

## Private Message Settings<a id="pms"></a>
```php
ACP > Extensions > Date Topic Starter Template > PMs settings
```

In here you can alter and create private messages that will be send to a host, when a user/applicant performs an action.<br>
![screenshot_6](https://user-images.githubusercontent.com/480857/41688398-513d7f24-74ec-11e8-8aa9-7ebbbb483712.png)

You can use various `tokens` that will be replaced within the actual private message. All are explained individually.

![screenshot_15](https://user-images.githubusercontent.com/480857/41689635-c969020c-74f1-11e8-95e7-39a548a40028.png)

Then you can select a **status** for a private message, a status for the action that is performed by the user.
1. **Application:** *Someone applies for an event.*
2. **Cancellation:** *Someone cancels his/her application for an event.*
3. **Withdrawal:** *Someone withdraws from an event after already being accepted.*

And then you can select a **language** for the private message. Choices are based on your installed board languages.<br>This way you can provide a translated private message for each language available on your board.

**Note:** Make sure to save any changes made to a private message before changing the **status** or **language**!

## Forum Settings<a id="forums"></a>
```php
ACP > Forums > Manage forums > "Your first forum" > Edit forum
```
By default all forums will have Date Topic Event Calendar extension **disabled**.<br>
Also when creating new forums, the settings will be set to disabled by default.<br>
This way you have full control over the forums where users should be able to create events.

If you scroll a bit down when editing a forum, you will find the **Extended Settings** panel.<br>
![screenshot_5](https://user-images.githubusercontent.com/480857/41688315-e4eea0e6-74eb-11e8-86ec-875d217b4a77.png)

* **Enable:**<br>*If you want users to be able to create events in this forum.<br>This will also automatically list this forum as an **Event Type**.*
* **Force:**<br>*If set to **"No"**, users can leave all fields blank (`0`) and it will not register as an event.<br>
If set to **"Yes"**, users creating an event will be required to fill in the following fields:*
  * Host
  * Date
  * Type
  * Location
    * Either preset location
    * Or a custom location
    * Or both

## Permissions<a id="permissions"></a>
```php
ACP > Permissions > Group permissions > "Registered Users" > User permissions
```
When installing the extensions, a few new permissions will be added.<br>
They are set for the `Registered Users` & `Administrators` group per default.<br>
For all other groups - `Newly Registered Users`, `Guests`, `Bots`, etc… - you will have to set the permissions manually.<br>
They can be found in `Global permissions > Group permissions` under the **phpBB Studio** tab.<br>
Both permissions are rather self explanatory:
* **Can post calendar topics**<br>*The user can create events and thus be a host.*
* **Can view the attendees**<br>*The user can view a list of people involved with an event,<br>albeit attending, applying, denied or withdrawn.*

![](https://user-images.githubusercontent.com/480857/41688207-75775884-74eb-11e8-84b6-4fa696141998.png)

## Logs<a id="logs"></a>
Various actions regarding this extension and its events are logged.<br>
We are using all the three available logs: `Admin`, `Moderator` and `User`.<br>
Below you will find a list of what actions are logged per type.
* **Admin log**
  * Location added
  * Location removed
  * All locations removed
* **Moderator log**
  * Private message sent after application
  * Private message sent after cancellation
  * Private message sent after withdrawal
* **User log**
  * A user:
    * Send application for an event
    * Cancels application for an event
    * Withdraws from an event
  * A host:
    * Accepts an application for an event
    * Denies an application for an event
    * Denies an already accepted user *(removes a user)*