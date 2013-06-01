# The XMPP Server

If you do want to use another XMPP server (actually you want to use your own), you'll have to install it. You have a lot of choices, such as Metronome, ejabberd, Prosody, Tigase, Openfire...

**Jappix recommends you Metronome because it was specially designed for Jappix purposes.** It is lightweight, easy to install, stable and offer great performances under load. It is fully compatible with all the Jappix tools, mostly you should use it because microblogging doesn't work correctly in Prosody (0.9 and less) and is very slow and heavy on resources in ejabberd. If you want to install it, just enter this command:

## Metronome

### Get Metronome

* Homepage: http://www.lightwitch.org/metronome
* Source: https://code.lightwitch.org/metronome/
* Clone: *hg clone https://code.lightwitch.org/metronome/*
* Download: https://code.lightwitch.org/metronome/archive/tip.zip

### Install Metronome

#### Dependencies

...

#### Clone source

...

#### Build source

...

#### Install build

...

### Configure Metronome

**You can [download the Jappix.com Metronome configuration file](https://github.com/jappix/jappix-tools/blob/master/metronome/configs/config_metronome.cfg.lua) (metronome.cfg.lua). This is the best example we can provide, fully working with Jappix. Feel free to reuse it for your personal usage, just change the jappix.com domain (and its subdomains) into your own.**

#### Registration module

...

#### Pubsub module

...

#### Directory module

...

## Subdomains on Metronome

...

## ejabberd

### Install ejabberd

```bash
sudo apt-get install ejabberd
```
Then, open the ejabberd configuration file and edit it with your options:
```bash
sudo nano /etc/ejabberd/ejabberd.cfg
```

If you need help with the configuration, please follow this (French, sorry) help about installing and configuring ejabberd under Ubuntu: http://blog-perso.onzeweb.info/2006/08/25/tutoriel-ejabberd-ubuntu/

### Configure ejabberd

**You can [download the Jappix.com ejabberd configuration file](https://github.com/jappix/jappix-tools/blob/master/ejabberd/configs/config_ejabberd.cfg.txt) (ejabberd.cfg). This is the best example we can provide, fully working with Jappix. Feel free to reuse it for your personal usage, just change the jappix.com domain (and its subdomains) into your own.**

#### Registration module

Due to lots of users complaining that they could not register new users on ejabberd through Jappix, here is the configuration you need to have to make it work:

```erlang
{access, register, [{allow, all}]}.
{registration_timeout, infinity}.
```

You must also enable the _mod_register_ with the proper rights:

```erlang
{mod_register, [
  {access, register}
]}
```

#### Pubsub module

The microblogging feature of Jappix requires a special configuration of your XMPP server: we must enable the persistant PEP items storage (it's logical, because a microblog must keep a history of the activity!).

In the configuration file of ejabberd, first enter this:
```erlang
{access, pubsub_createnode, [{allow, all}]}.
```
Then, enter this for the _mod_pubsub_ module:
```erlang
{access_createnode, pubsub_createnode},
{ignore_pep_from_offline, false},
{last_item_cache, false},
{max_items_node, 1000000},
{plugins, ["flat", "pep"]}]
```

When you're done, restart ejabberd and check there is no error.

#### Directory module

The user search feature of Jappix requires the server to provide a directory service (aka vJUD, _virtual Jabber User Directory_). It should be already enabled in the default ejabberd configuration.

If not, enable the _mod_vcard_ module by adding a new item to the module list.

## Subdomains on ejabberd

Each ejabberd module providing an XMPP service (like a MUC server or a vJUD server) use a subdomain, mapped to your root XMPP domain.

For instance, our ejabberd is running _jappix.com_, our MUC server is _muc.jappix.com_.

In some cases you need to create the proper DNS entries for your domain name to enable access to all these ejabberd services running on subdomains.