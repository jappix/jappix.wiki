# Anonymous groupchat client

You can integrate Jappix on your website by enabling the anonymous mode, allowing your server auto-creating anonymous account.

## XMPP server configuration

### Metronome

We first need to add our anonymous host. Open your configuration file that should be in _/usr/local/etc/metronome/metronome.cfg.lua_ and paste the VirtualHost configuration:

```lua
VirtualHost "anonymous.jappix.com"
	enabled = true
	authentication = "anonymous"
	allow_anonymous_multiresourcing = true
	allow_anonymous_s2s = true
	anonymous_jid_gentoken = "Jappix Anonymous User"
	anonymous_randomize_for_loopback = true
```

Then make your changes and restart Metronome:

```bash
sudo metronomectl restart
```

### ejabberd

In a first, we have to add a line to the configuration file of our XMPP server: ejabberd.

Open _/etc/ejabberd/ejabberd.cfg_ and paste this line into your virtual host definition (replace _example.org_ with your hostname):
```erlang
{host_config, "example.org", [{auth_method, [internal, anonymous]}]}.
```
If you use a LDAP authentication :
```erlang
{host_config, "example.org", [{auth_method, [ldap, anonymous]}]}.
```
Then, restart ejabberd to reload your configuration:
```bash
sudo /etc/init.d/ejabberd restart
```

### Prosody

We first need to add our anonymous host. Open your configuration file that should be in _/etc/prosody/prosody.cfg.lua_ and paste the VirtualHost configuration:

```lua
VirtualHost "anonymous.jappix.com"
	enabled = true
	authentication = "anonymous"
	allow_anonymous_multiresourcing = true
	allow_anonymous_s2s = true
```

Then make your changes and restart Prosody:

```bash
sudo prosodyctl restart
```

## Jappix configuration

The anonymous URL works like this: _http://{JAPPIX_URL}/?r={ROOM}&n={NICK}_

Then, to integrate it, you've got two choices (paste the given HTML code on your website and adapt it):

* A direct URL:
```html
<a href="https://jappix.com/?r=support@muc.jappix.org" target="_new">Join our groupchat</a>
```

* A form:
```html
<form action="https://jappix.com/" method="get">
        <input type="hidden" name="r" value="support@muc.jappix.org" />
        <input type="text" name="n" />
        <input type="submit" value="Go" />
</form>
```

Please note that, even though the anonymous mode is enabled, Jappix will be able to work with the "private" mode too.