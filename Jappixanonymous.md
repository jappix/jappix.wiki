# Anonymous groupchat client

You can integrate Jappix on your website by enabling the anonymous mode, allowing your server auto-creating anonymous account.

## ejabberd configuration

In a first, we have to add a line to the configuration file of our XMPP server: ejabberd. If you do not use it, please refer to your own XMPP server documentation ([Prosody](http://prosody.im/doc/anonymous_logins)).

Open _/etc/ejabberd/ejabberd.cfg_ and paste this line into your virtual host definition (replace _example.org_ with your hostname):
```erlang
{host_config, "example.org", [{auth_method, [internal, anonymous]}]}.
```
If you use a ldap authentication :
```erlang
{host_config, "example.org", [{auth_method, [ldap, anonymous]}]}.
```
Then, restart ejabberd to reload your configuration:
```bash
sudo /etc/init.d/ejabberd restart
```
You're done!

## Jappix configuration

The anonymous URL works like this: _http://{JAPPIX_URL}/?r={ROOM}&n={NICK}_

Then, to integrate it, you've got two choices (paste the given HTML code on your website and adapt it):

* A direct URL:
```html
<a href="https://www.jappix.com/?r=jappix@conference.codingteam.net" target="_new">Join our groupchat</a>
```

* A form:
```html
<form action="https://www.jappix.com/" method="get">
        <input type="hidden" name="r" value="jappix@conference.codingteam.net" />
        <input type="text" name="n" />
        <input type="submit" value="Go" />
</form>
```

You can use it to join a IRC chan, thanks to the XMPP IRC gateways. You can use our official service's gateway, with this room string: _chan%irc.server.com@irc.jappix.com_. As an example with the Toile-Libre IRC chan, it will give you: _https://www.jappix.com/?r=toile-libre%irc.toile-libre.org@irc.jappix.com_

Please note that, even though the anonymous mode is enabled, Jappix will be able to work with the "private" mode too.
