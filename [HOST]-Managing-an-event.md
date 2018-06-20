# Managing an Event

1. **[Manage attendees](#manage-attendees)**
   * [Sections](#sections)
   * [Columns](#columns)
2. **[Application reasons](#application-reasons)**
3. **[Private Messages](#private-messages)**
4. **[Cancel event](#cancel-event)**

## Manage attendees
A host can manage the attendees through the **Manage** button available on the `viewtopic` page.<br>
The button is located in the ***Participants*** panel at the top of the page.<br>
Clicking the button will prompt a pop up from where you can perform all sorts of actions.<br>
It will show a list of users in any way involved with the event; *attending, applying, withdrawn, etc.*<br>
There is also an option to go to **"Full Screen"** mode, which shows the form as a regular page.

> ![ACP Settings](https://phpbbstudio.com/images/dtst/managingevent.png)

As you can see above, the management page consists of five sections and three columns:
### Sections
1. ✔️  **Accepted**<br>*A user has been accepted by the host.*
2. &nbsp;❓ **Pending**<br>*A user has applied for this event.*
3. ❌ **Denied**<br>*A user has been denied by the host.*
4. 👈 **Withdrawn**<br>*A user has withdrawn from the event, after already being accepted.*
5. 👈 **Canceled**<br>*A user has canceled the application.*
### Columns
1. **User information**<br>*Shows specific information about this particular user.*
   * :bust_in_silhouette: The username
   * &nbsp;❓ The time the user applied.
   * ✔️ The time the user was accepted.
   * ❌ The time the user was denied/withdrew/canceled.
2. **Application reason**<br>*The reason why this user wants/wanted to join.*<br>
 :warning: &nbsp; *Reasons are **required** for users!*
3. **Host actions and reason**
   * **Actions**
     * ✔️ *Accept*
     * &nbsp;❓ &nbsp;*Leave as pending*
     * ❌ *Deny*
   * **Reason**<br>*The reason why this user was accepted/denied by the host.*<br>
:warning: &nbsp; *Reasons are **optional** for hosts!*<br>
:warning: &nbsp; *Reasons for accepted users only show up on the **Full Screen** page!*<br>
:warning: &nbsp; ***0/255** is for the amount of characters used and allowed for reasons!*

## Application reasons
When a **host** accepts an **applicant** into the event, the reason provided by the applicant will be automatically posted as a reply in the topic. The poster of this reply will either be the applicant itself or an assigned user/bot by the admin.

![screenshot_11](https://user-images.githubusercontent.com/480857/41688915-5b928ff8-74ee-11e8-8c26-6136c90191db.png)

## Private Messages
When a user ***applies***, ***cancels*** an application or ***withdraws***, a **private message** is send to the *host*.<br>
These pm's are created and written by the Administrator in the *ACP*.<br>
The sender of the private message is either the applicant or an assigned user/bot by the admin.
A PM notification is provided if correctly set in UCP.

![screenshot_4](https://user-images.githubusercontent.com/480857/41688762-a8b7edba-74ed-11e8-9b80-ed91ba12f3a3.png)

## Cancel event
A host also has the possibility to **cancel** the event.<br>
This is possible by pressing the :no_entry_sign: **`Cancel event`** on the *`viewtopic`* page.<br>
A board notification will be send to all the **accepted** participants of the event, only.<br>
Once an event is canceled, it is ***not*** possible to recreate an event in the same topic!<br>

![screenshot_10](https://user-images.githubusercontent.com/480857/41688837-fc7495a2-74ed-11e8-92f5-6729ab042973.png)