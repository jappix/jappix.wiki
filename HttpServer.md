# The HTTP Server

The first step to perform when you want to install Jappix on your server is to install a web server HTTPd like Apache, lighttpd or nginx:

* Apache, while being easier to configure and having some more features is unsuggested in memory constrained environments.
* Lighttpd, is a light alternative. Which does perform better on less powerful systems as it isn't intensively resource demanding, but is slightly more difficult to configure and is lacking (being lightweight) some of the features Apache has out of the box.
* Nginx, is also Jappix compatible. As fast as lighttpd, it is a really good alternative.

In this help, we are just installing additional modules to make Jappix work better:
## Modules
You can install the needed modules with the command below (debian based systems):

```bash
apt-get install php5-gd php5-curl
```

**Notice: PHP version should be greater than 5.3.5, since some users of lower versions reported us issues due to non-existent functions that Jappix uses!**

PHP on Gentoo requires +gd and +hash, use the command below to remerge php accordingly (or add the keywords to your /etc/portage/keywords.use before recompiling)

```bash
USE="gd hash" emerge php
```

## You're done!

That's it, now you can restart your Apache server with this command:
```bash
/etc/init.d/apache2 restart
```
Or your lighttpd server:
```bash
/etc/init.d/lighttpd restart
```

Or your nginx server:
```bash
/etc/init.d/nginx restart
```