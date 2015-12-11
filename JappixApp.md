# The Jappix Application

Now, let's install Jappix on your server. Then, you will learn how to configure it.

## Get the package

The Jappix application installation is really simple: download the latest release on the [project website](http://jappix.org/) and extract the tarball/zip archive.

Then, put the extracted files in your web directory. You can send it to your server with a FTP client, or with SSH.

When this is done, open your Web browser and display Jappix. Then, follow the install tool to process the next step.

**Note: Openfire users may use [this plugin](http://community.igniterealtime.org/docs/DOC-2195) to setup Jappix. Remember that we don't own this plugin, which means that the bundled Jappix might be out of date.**

## Main configuration

### Service name
Write here the service name of your Jappix setup. e.g.: _Free chat_

### Service description
Write here the service description of your Jappix setup. e.g.: _A free chat to discuss with your friends!_

### Owner name
Write here the Jappix service owner name, which will be displayed in Jappix Desktop information box. Leave this blank if you don't want to display any owner information.

**Notice: in order to display the owner name, you also need the owner website to be defined.**

### Owner website
Write here the Jappix service owner website, associated to the owner name. Leave this blank if you don't want to display any owner information.

**Notice: in order to display the owner website, you also need the owner name to be defined.**

### Legal disclaimer
Paste here your Jappix service legal disclaimer page URL. It is recommended to have one for legal responsibility and law reasons in some countries. It is also a must-have for big Jappix services.

**Notice: as an example, you can read the legal disclaimer of Jappix.com at: https://legal.jappix.com/.**

### Resource
The default connection resource for the users who login through your Jappix node. Can be changed by the user using the connection form. This applies to Jappix Desktop, Jappix Mobile and Jappix Mini. e.g.: _user@server.tld/Resource (stamp)_.

### Lock the host
Choose whether to allow users to login to the XMPP server they want or not. You should enable it if using a restricted BOSH (Metronome/ejabberd/Prosody/Openfire's internal BOSH).

### Anonymous mode
Choose whether to allow anonymous mode or not, using the defined anonymous XMPP host. This applies to Jappix Desktop, Jappix Mobile and Jappix Mini.

### Registration allowed
Choose whether to allow the registration of new accounts through your Jappix node or not. If disabled, the registration forms will be locked on Jappix Desktop and Jappix Mini.

### HTTP authentication
Enable this option if your Jappix is protected with HTTP authentication credentials, including an username and a password.

### Manager link
Choose whether to show a link to the manager or not. It is recommended you disable it if you are providing a public service.

### Groupchats to join
Enter the groupchats to be joined when the Jappix Desktop user comes online, separate each one with a comma. e.g.: _test@muc.jappix.com_, _mini@muc.jappix.com_

### Suggest groupchats
Choose whether to suggest groupchats to be joined before the UI shows up or not. The user will be required to select at least one groupchat to continue. Requires a list of groupchats to be defined (see the previous option).

### Encryption
Choose whether your server provide HTTPS support or not (will hide the secured version link if not).

### HTTPS storage
Choose whether to allow file storage through HTTPS or not (for social channel and message attachments). If not checked, all the files will be stored using HTTP.

### Force HTTPS
Choose whether to force HTTPS or not (will redirect HTTP to HTTPS). If enabled, Jappix Manager will still be accessible using HTTP if you need to disable it (in case of HTTPS issues).

### Compression
Choose whether to compress files or not, using GZip. This also applies to JS and CSS files optimization. It is **strongly recommended** to enable it, because it will reduce your bandwidth usage (by more than a half).

**Warning: it is known that powerless servers or overloaded servers cannot generate Jappix cache, due to our fabulous JS optimization script (PHP timeouts after 30 seconds). Remember that after the cache is generated, a static file is served really fastly. To fix it, disable the compression. You can also disable it manually by passing the _compression_ tag value from _on_ to _off_ in the main.xml file, located in _./store/conf/_.**

### Caching
Choose whether to cache files or not (client-side), using Last-Modified & Expires headers. It is **strongly recommended** to enable it, because it will significantly reduce your bandwidth usage.

**Notice: users using Quercus Java-based PHP engine may need to disable caching. Otherwise, users accessing Jappix for the second time will get a CSS-less & JS-less page (white page with text only).**

### Statistics
Choose whether to enable usage stats or not. Disabling it will make Jappix app load a little bit faster and reduce the number of server's hard disk drive access. These stats, when enabled, are available in Jappix Manager.

## Hosts configuration

### Main host
Write here the main XMPP host. If you want to setup your own XMPP server, please read [[the XMPP server|XmppServer]]. e.g.: _server.tld_.

Notice: if you want to use the Jappix.com service, write: _jappix.com_. To use it, you must also use our own BOSH service.

### Groupchat host
Write here the groupchat XMPP host (MUC). If you want to setup your own XMPP server, please read [[the XMPP server|XmppServer]]. e.g.: _muc.server.tld_ or _conference.server.tld_.

Notice: if you want to use the Jappix.com service, write: _muc.jappix.com_.

### Pubsub host
Write here the Pubsub XMPP host. If you want to setup your own XMPP server, please read [[the XMPP server|XmppServer]]. e.g.: _pubsub.server.tld_.

Notice: if you want to use the Jappix.com service, write: _pubsub.jappix.com_.

### Anonymous host
Write here the anonymous XMPP host. If you want to setup your own XMPP server, please read [[the XMPP server|XmppServer]]. e.g.: _anonymous.server.tld_ or _anon.server.tld_.

Notice: if you want to use the Jappix.com service, write: _anonymous.jappix.com_. To use it, you must also use our own BOSH service.

### Directory host
Write here the directory XMPP host (VJUD). If you want to setup your own XMPP server, please read [[the XMPP server|XmppServer]]. Remember only Metronome and ejabberd implement this, if you are using another XMPP server, you'd better use our own VJUD service e.g.: _vjud.server.tld_ or _users.server.tld_.

Notice: if you want to use the Jappix.com service, write: _vjud.jappix.com_.

### STUN host
Write here the STUN host, which is used for clients to discover their local & Internet IPs as well as their opened Internet ports. Required in most environments when calling someone using Jingle. e.g.: _stun.server.tld_.

Notice: if you want to use the Jappix.com service, write: _stun.jappix.com_.

### BOSH host
Write here the BOSH XMPP host. If you want to setup your own BOSH server, please read [[the BOSH server|BoshServer]]. e.g.: _http://server.tld:5280/http-bind_.

Notice: the Jappix.com BOSH service is available at: _https://bind.jappix.com/_, though you cannot use it from an external server (works only with Jappix.com XMPP accounts).

### WebSocket host
Write here the WebSocket XMPP host. e.g.: _ws://server.tld:5280/xmpp-websockets_.

Notice: if you want to use the Jappix.com service, write: _wss://websocket.jappix.com/_ (works only with Jappix.com XMPP accounts).

### Use the built-in BOSH proxy
Choose whether to use a built-in PHP BOSH proxy or not. Remember **it does not** replace a BOSH server. It was only made to allow the usage of cross-domain features of Jappix Mini using obsolete browsers. It is also a good way to use Jappix on standards ports (80 and 443), and to use a secured connection (HTTPS).

**Warning: it is known that some users cannot get the proxy to work (Windows servers are affected). If so, you should try installing cURL for PHP. If it does not fix your issue, you will have to disable it through Jappix Manager (_Configuration_ tab).**

**Notice: it is not recommended to use the built-in proxy with lots of users. Each user generates a PHP process which consumes about 5Mio of memory, and every PHP servers have a maximum number of active processes (generally 4). Consider using this Jappix feature if you are only a few people using the same service!**

## Configuration tricks

Some configuration options are not accessible through the Web interface, because they are not usually in use or may disturb some users.

The folder containing the configuration files is: _./store/conf/_

### Dynamic protocol
If you want Jappix to use either HTTP or HTTPS (depending on the protocol in use by the user) for any configuration address, replace _http://_ or _https://_ by _{PROTOCOL}://_. Please note that saving configuration through the manager will erase it. e.g.: _{PROTOCOL}://sub.server.tld/_

### TURN host
Write here the TURN host, which is used for clients to proxy WebRTC call stream when they are behind a restrictive NAT. Required in 10% of use cases to get Jingle feature to work. e.g.: _turn.server.tld_.

### TURN host username
Write here the TURN host username, which is required in case your TURN server is not anonymous and makes authentication mandatory. e.g.: User01.

### TURN host password
Write here the TURN host password, which is required in case your TURN server is not anonymous and makes authentication mandatory. e.g.: PasswordSecret0123.

### Main BOSH host

You can define a special BOSH host to be used with the main Jappix (Desktop and Mobile), which will not apply to Jappix Mini (the default BOSH host will be used).

Open the _hosts.xml_ file and change the _<bosh_main />_ element content with the desired server address. e.g.: _http://bosh.server.tld/_

**Notice: applying a value to this field will result in inactivating the default BOSH field!**

### Mini BOSH host

You can define a special BOSH host to be used with Jappix Mini, which will not apply to Jappix Desktop and Jappix Mobile (the default BOSH host will be used).

Open the _hosts.xml_ file and change the _<bosh_mini />_ element content with the desired server address. e.g.: _http://bosh.mini.server.tld/_

**Warning: be sure that your BOSH service allows POST and GET requests (GET requests using JSON+XML for the cross-domain hack).**

**Notice: applying a value to this field will result in inactivating the default BOSH field!**

### Static host
You can define a static host, which will serve static files via the Get.php API. It is recommended to use it when you have a great load to distribute the service on different servers.

Open the _hosts.xml_ file and change the _<static />_ element content with the desired server address. e.g.: _http://static.server.tld/_

**Notice: if serving statics behind a proxie, you may have to rewrite URLs for the static system to work from Jappix Mini and some other components. If you have any issue serving statics from such setups, be aware this is a known problem and that you are responsible from fixing it from your frontend server rewrite rules.**

### Upload host
You can define an upload host, which will be used to serve them to users. Remember that your main server will still handle uploaded files (because of cross-domain issues for upload process). File will just be shared on the upload domain you defined.

Open the _hosts.xml_ file and change the _<upload />_ element content with the desired server address. e.g.: _http://upload.server.tld/_

### Analytics
You can track Jappix visitors using Piwik as your analytics system.

Open the _main.xml_ file and change the _<analytics_track />_ element content with _on_ or _off_.

**Notice: the analytics feature will only work if you toggle it to _on_ and you specify both the Analytics URL field and the Analytics Tracking ID (see below).**

### Analytics URL
You can specify the Piwik URL, so that Jappix can create appropriate tracking code.

Open the _main.xml_ file and change the _<analytics_url />_ element content with your Piwik URL. e.g.: _http://analytics.server.tld/_

**Notice: don't specify the full path to the Piwik tracking script! Jappix only requires the Piwik URL root.**

### Analytics Tracking ID
You can specify the Piwik Tracking ID, so that Jappix can create appropriate tracking code.

Open the _main.xml_ file and change the _<analytics_id />_ element content with your Piwik Tracking ID. e.g.: _15_

**Notice: you can get this Tracking ID after you created the appropriate Piwik website to track. Get this ID from the Piwik settings.**

### Advertising
You can earn money by displaying tiny ads on your Jappix Desktop homepage.

Open the _main.xml_ file and change the _<ads_enable />_ element content with _on_ or _off_.

**Notice: the advertising feature will only work if you toggle it to _on_ and you specify either the Advertising Key (Standard) field or the Advertising Key (Content) field - or both (see below).**

### Advertising Key (Standard)
You can specify the BackLinks.com standard links key.

Open the _main.xml_ file and change the _<ads_standard />_ element content with your standard links key. e.g.: _YVPQ-39MK-YHG6_

### Advertising Key (Content)
You can specify the BackLinks.com content links key.

Open the _main.xml_ file and change the _<ads_content />_ element content with your content links key. e.g.: _49B2-3XJB-SYFN_

### AdSense Client ID
You can specify the AdSense client ID if you want to enable ads on Jappix Mini.

Open the _main.xml_ file and change the _<gads_client />_ element content with your key. e.g.: _ca-pub-0745225883972414_

### AdSense Slot
You can specify the AdSense slot key if you want to enable ads on Jappix Mini.

Open the _main.xml_ file and change the _<gads_slot />_ element content with your slot key. e.g.: _7019232609_

### Register API
You can force registrations to be handled through Jappix built-in Register API, enabling you to lock in-band XMPP registrations and force users to register through your Jappix instance. This helps you fight spam users by adding a small CAPTCHA code that people registering have to fill.

Open the _main.xml_ file and change the _<register_api />_ element content with _on_ or _off_.

### Recover API
You can allow users to recover their passwords through the provided Recover API. This depends on Metronome's mod_register_json, ensure you run Metronome and you enabled this module.

Open the _main.xml_ file and change the _<recover_api />_ element content with _on_ or _off_.

**Notice: the Recover API will only be used for the XMPP host you defined in your hosts configuration, if your node allows external connections, the users will be unable to recover their external account's password.**

### XMPP Daemon
You can specify which XMPP daemon (XMPPd) you are using, so that the Register API (see above) knows what to do when an user asks to register a new account.

Open the _main.xml_ file and change the _<xmppd />_ element content with your XMPPd name, in lower case. e.g.: _metronome_

**Notice: the Register API only supports Metronome and ejabberd for now.**

### XMPP Daemon Control Command
You can specify the command to call your XMPPd control interface, so that the Register API (see above) can execute the account registration command when an user requests to.

Open the _main.xml_ file and change the _<xmppd_ctl />_ element content with the absolute path to your XMPPd control command. e.g.: _/usr/local/bin/metronomectl_

**Notice: the XMPPd control interface will be executed as root: check www-data (your webserver user) is authorized in the sudoers file (important: only allow www-data to use sudo for your XMPPd control tool!). We use sudo to be able to call the control interface from PHP.**

**/etc/sudoers config example:**
> www-data ALL= NOPASSWD: /usr/local/bin/metronomectl