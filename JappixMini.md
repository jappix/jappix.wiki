# The Jappix Mini mini-chat

To provide your users a mini-chat, similar to the one Facebook designed, we built Jappix Mini.

**For developers: you may be looking for the [Jappix Mini API spec](MiniApi).**

## Installation

**Notice: an installation assistant is available on the [Jappix Mini website](https://mini.jappix.com/). This is based on the Jappix.com service. Don’t use it if you want to use your own node.**

To use it on your website, simply put this code on all your page _head_ elements:

```html
<script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>

<script type="text/javascript">
        jQuery.ajaxSetup({cache: true});
        
        jQuery.getScript('http://my.jappix.tld/php/get.php?l=en&t=javascripts&g=mini.xml', function() {
                // Define groupchats here
                MINI_GROUPCHATS = [];
                MINI_PASSWORDS = [];
                
                // Define chats here
                MINI_CHATS = [];
                
                // Add an animation
                MINI_ANIMATE = true;
                
                // Define the user nickname
                MINI_NICKNAME = "Nickname";
                
                // Random user nickname (if no nickname)
                MINI_RANDNICK = true;
                
                // Override the default session resource
                MINI_RESOURCE = "MyOwnResource";
                
                // Connect the user
                // Notice: exclude "user" and "password" if using anonymous login
                JappixMini.launch({
                	connection: {
				user: 'user',
				password: 'password',
				domain: 'jappix.com',
				resource: 'MyOwnResource'
                	},
                	
                	application: {
				network: {
					autoconnect: false
				},
				
				interface: {
					showpane: true
				}
                	},


                });
        });
</script>
```

If your website is yet using jQuery, you'd better removing the jQuery-related line! Note that we get jQuery from Google's CDN to improve performances, but you can also include jQuery from your own Jappix service by adding _&f=jquery.js_ at the end of the Jappix Mini JS URL.

Replace _l=en_ in the JS (script) URLs with "get.php" with your language. So that, if I am french, I will put _l=fr_.

Note that the default BOSH server you put in the hosts configuration will be used.

## Configuration

### Account connection
Then, simply fill the launchMini() function with the correct parameters. You can use PHP to fill this in your HTML page, depending on the website user who is logged in. Please note that if you use anonymous login, only put the domain, like this:
```launchMini(false, true, "anonymous.jappix.com");```

### User nickname
To specify an user nickname (which can be generated with PHP from a database), you can use the _MINI_NICKNAME_ global. Please note that you can safely remove it and the account nick will be used.

### Groupchats to join
To automatically join groupchats when logged in, add them in the MINI_GROUPCHATS array, like this:
```MINI_GROUPCHATS = ["support@muc.jappix.org", "mini@muc.jappix.com"];```

If you want to specify a password for a room to join, use the MINI_PASSWORDS array, with the elements sorted in the same order as they are in the groupchats array:
```MINI_PASSWORDS = ["password_1", "password_2"];```

Please note that you can safely remove all these stuffs, it will not hurt Jappix Mini!

### Chats to open
As for groupchats, you can make Jappix Mini open chats with some users once connected. Add them in the MINI_CHATS array, like this:
```MINI_CHATS = ["valerian@jappix.com", "julien@jappix.com"];```

### Chats to suggest
To suggest the user a list of chats, add them in the MINI_SUGGEST_CHATS array, like this:
```MINI_SUGGEST_CHATS = ["valerian@jappix.com", "julien@jappix.com"];```

They will then appear in a list in the Jappix Mini roster, when clicking on the chat join button.

### Groupchats to suggest
To suggest the user a list of groupchats, add them in the MINI_SUGGEST_GROUPCHATS array, like this:
```MINI_SUGGEST_GROUPCHATS = ["support@muc.jappix.org", "mini@muc.jappix.com"];```

They will then appear in a list in the Jappix Mini roster, when clicking on the chat join button.

If you want to specify a password for a room to join, use the MINI_SUGGEST_PASSWORDS array, with the elements sorted in the same order as they are in the groupchat suggest array:
```MINI_SUGGEST_PASSWORDS = ["password_1", "password_2"];```

### Extra-features

You can call the _disconnectMini()_ function anytime and anywhere to reset Jappix Mini to its initial look and disconnect the user (if logged in).

## Usage

Jappix Mini is pretty simple to use. Here are some tips on how you can use it best.

### Keyboard shortcuts
We added some keyboard shortcuts to Jappix Mini to make it as easy to use as possible:

1. To show the next chat, press the **Tabulate** key
2. To close the current chat, press the **Escape** key
3. To navigate through buddies when roster is opened, use the **Up** and **Down** arrows
4. To start a new chat with a roster buddy, press **Enter** on the selected buddy
5. You can filter roster buddies to make things simpler, start to type the beginning of the buddy name to search for it

### Mouse shortcuts
You can easily hide any Jappix Mini element using the mouse:

1. When the buddy list is opened, **click** away to hide it
2. When a chat is opened, **double-click** away to hide it