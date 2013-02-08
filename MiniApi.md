# Jappix Mini API

Jappix Mini is an embeddable mini chat, traditionally used to do groupchats. You can also embed it in any social-related website with private user content, like a private user chat account with some friends in the roster.

To achieve such things, you will need to manipulate Jappix Mini from your own JavaScript code. This documentation page describes the functions that can be called from anywhere.


## Manage the globals

Jappix Mini globals can be accessed and modified from anywhere on your page. It means you can proceed any configuration change wanted, but you can also access information about the current logged-in user.

### Configuration

Jappix Mini configuration can be accessed and changed.

Here is a list of the available globals, with a small explanation of each:

#### Account connection

* **MINI_USER** - Define the XMPP account username _(default: null - example: 'valerian')_
* **MINI_DOMAIN** - Define the XMPP account domain _(default: null - example: 'jappix.com')_
* **MINI_PASSWORD** - Define the XMPP account password _(default: null - example: '123MySuperPassword')_
* **MINI_RESOURCE** - XMPP resource to be used on connection, in XID: user@server.tld/resource _(default: JAPPIX_RESOURCE + ' Mini' - example: 'Movim Website')_

#### Jappix Mini behavior

* **MINI_AUTOCONNECT** - Autoconnect on Jappix Mini load _(default: false - example: true)_
* **MINI_SHOWPANE** - Automatically show the Jappix Mini roster once connected _(default: false - example: true)_
* **MINI_ANIMATE** - Display an animated chat bubble when Jappix Mini is not connected _(default: false - example: true)_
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

> **Notice: remember that for some of them, you will need to call again the functions that use them. If you want to test your dynamic change but you don't know which function to trigger, it is generally recommended to start by disconnecting session and reseting Jappix Mini using disconnectMini() (proper way) or disconnectedMini() (dirty - force - way).**

### Context

...

## Manage the connection

### Connect the user

...


## Manage the buddy list

### Add a new friend

...


## Manage the chats

### Open a new chat

...