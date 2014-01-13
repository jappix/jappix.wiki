# Jappix Mini API

Jappix Mini is an embeddable mini chat, traditionally used to do groupchats. You can also embed it in any social-related website with private user content, like a private user chat account with some friends in the roster.

To achieve such things, you will need to manipulate Jappix Mini from your own JavaScript code. This documentation page describes the functions that can be called from anywhere.

**For website owners: you may be looking for the [Jappix Mini installation doc](JappixMini).**

## Manage the globals

Jappix Mini globals can be accessed and modified from anywhere on your page. It means you can proceed any configuration change wanted, but you can also access information about the current logged-in user.

### Configuration

Jappix Mini configuration can be accessed and changed.

Here is a list of the available globals, with a small explanation of each:

#### Account connection

* **MINI_RESOURCE** - XMPP resource to be used on connection, in XID: user@server.tld/resource _(default: JAPPIX_RESOURCE + ' Mini' - example: 'Movim Website')_

#### Jappix Mini behavior

* **MINI_AUTOCONNECT** - Autoconnect on Jappix Mini load _(default: false - example: true)_
* **MINI_SHOWPANE** - Automatically show the Jappix Mini roster once connected _(default: false - example: true)_
* **MINI_ANIMATE** - Display an animated chat bubble when Jappix Mini is not connected _(default: false - example: true)_
* **MINI_DISABLE_MOBILE** - Disable Jappix Mini on mobile devices (phones and tablets) _(default: false - example: true)_
* **MINI_ERROR_LINK** - Change the link to the support page for users having trouble getting Jappix Mini to work _(default: 'https://mini.jappix.com/issues' - example: 'http://support.company.tld/chat/jappix_mini.html')_

#### Chat configuration

* **MINI_CHATS** - List of chats to be autojoined _(default: [] - example: ['valerian@jappix.com', 'julien@jappix.com'])_
* **MINI_SUGGEST_CHATS** - List of chats to be suggested on connect _(default: [] - example: ['support.operator.1@jappix.com', 'support.operator.2@jappix.com'])_

#### Groupchat configuration

* **MINI_RANDNICK** - Instead of asking anonymous users their nickname, randomize it _(default: false - example: true)_
* **MINI_NICKNAME** - Define the user nickname for groupchats _(default: '' - example: 'Valerian')_
* **MINI_GROUPCHATS** - List of groupchats to be autojoined _(default: [] - example: ['prosody@conference.prosody.im', 'jappix-dev@muc.jappix.com'])_
* **MINI_PASSWORDS** - Passwords linked to the MINI_GROUPCHATS list, for private groupchats _(default: [] - example: [null, 'JappixDevRoomPassword'])_
* **MINI_SUGGEST_GROUPCHATS** - List of groupchats to be suggested on connect _(default: [] - example: ['mini@muc.jappix.com', 'movim-dev@conference.movim.eu'])_
* **MINI_SUGGEST_PASSWORDS** - Passwords linked to the MINI_SUGGEST_GROUPCHATS list, for private groupchats _(default: [] - example: [null, 'MovimDevRoomPassword'])_
* **MINI_GROUPCHAT_PRESENCE** - Log the users who join and leave the room in the chat view, in addition to the roster view for groupchats _(default: false - example: true)_

> **Notice**: remember that for some of them, you will need to call again the functions that use them. If you want to test your dynamic change but you don't know which function to trigger, it is generally recommended to start by disconnecting session and reseting Jappix Mini using JappixMini.disconnect() (proper way) or JappixMini.disconnect() (dirty - force - way).

### Context

Jappix Mini current context can be accessed from your code.

This means you can know what is the XID of the current logged in user and what is the connection state.

#### Know if there is an active connection

You can know if there is an active Jappix Mini session by calling **JappixCommon.isConnected()** (returns: true or false).

#### Retrieve the connected user information

If you detected an active connection (see above), you can then retrieve the connected user information:

* **XID**: JappixCommon.getXID() - Returns the user XID if not anonymous (example: 'valerian@jappix.com')
* **Username**: JappixCommon.getUsername() - Returns the username if not anonymous (example: 'valerian')
* **Domain**: JappixCommon.getDomain() - Returns the domain (example: 'jappix.com')
* **Password**: JappixCommon.getPassword() - Returns the password if not anonymous (example: '123MySuperPassword')
* **Ressource**: JappixCommon.getResource() - Returns the resource (example: 'Jappix Mini (29238281)')

You can also filter the XID address:

* **Bare XID**: JappixCommon.bareXID(getXID()) - Returns the normalized XID without the resource part
* **Full XID**: JappixCommon.fullXID(getXID() + '/' + JappixCommon.getResource()) - Returns the normalized XID with the resource part


## Manage the connection

The Jappix Mini connection can be managed from anywhere. Please see functions above to check the connection state (user online?) before using the functions described below in your code.

### Connect the user

The user can be connected following this process:

* **Launch Jappix Mini**: _JappixMini.launch_(object **_options_**) - _example: JappixMini.launch(options)_

### Disconnect the user

The user can be disconnected following this process:

* **Disconnect Jappix Mini**: _JappixMini.disconnect_()

## Manage the presence

User presence can be changed anytime using the following function:

* **Update presence**: _JappixMini.presence_(string **_type_**, string **_show_**, bool **_priority_**, string **_status_**, string **_to_**, string **_password_**, bool **_limit_history_**, function **_handler_**)

Note that all the function parameters are facultative. If you want to avoid defining one, just set it to **_undefined_**.

## Manage the chats

### Open a new chat/groupchat

You can initiate a new chat calling:

* **New chat**: _JappixMini.chat_(string type, string xid, string nick, string hash, string pwd, bool show_pane) - _example: JappixMini.chat('groupchat', 'movim@conference.movim.eu', 'Valerian', hex_md5('movim@conference.movim.eu'))_

## Manage the UI

Jappix Mini UI (User Interface) can be manipulated from anywhere. Please, avoid to make direct DOM change from your code without using Jappix Mini functions. This could lead to unexpected Jappix Mini - _but this could also work_.

### Manage roster UI

You can open and close the roster UI using the following functions:

* **Open the roster UI**: JappixMini.showRoster()
* **Close the roster UI**: JappixMini.hideRoster()

### Resolve UI bugs

If the UI seems to be visually buggy or frozen, try to refresh it.

Those functions should never be called since they are automatically triggered when needed. We just documented them in case you **really** need them for a particular purpose:

* **Update the roster height**: JappixMini.adaptRoster() - Useful if the roster size seems to small or too big
* **Update the chat overflow stack**: JappixMini.updateOverflow() - Useful when opened chat list seems to be too wide for the screen

### Common UI

* **Update notification counter**: JappixMini.notifyCounters() - Reprocess the total number of pending notifications (incoming messages for instance)

### Roster UI

* **Update roster buddies counter**: JappixMini.updateRoster() - Reprocess the total number of connected buddies in your roster
* **Close the prompt popup**: JappixMini.closePrompt() - The prompt popup is the little popup you can see when you need to enter your nickname or a password

### Chat UI

* **Scroll in a chat**: JappixMini.messageScroll(string **_hash_**, int **_position_**) - Useful to scroll to a position in the opened chat (chat must be visible)
* **Clear chat notifications**: JappixMini.clearNotifications(string **_hash_**) - Clear all the notifications for a given chat hash (MD5 of the XID)