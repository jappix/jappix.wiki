# The HTTP Server

The first step to perform when you want to install Jappix on your server is to install a web server HTTPd like Apache, lighttpd or nginx:

* **Apache**, while being easier to configure and having some more features is unsuggested in memory constrained environments.
* **lighttpd**, is a light alternative. Which does perform better on less powerful systems as it isn't intensively resource demanding, but is slightly more difficult to configure and is lacking (being lightweight) some of the features Apache has out of the box.
* **nginx**, is also Jappix compatible. As fast as lighttpd, it is a really good alternative.

In this help, we are just installing additional modules to make Jappix work better:
## Modules
You can install the needed modules with the command below (debian based systems):

```bash
apt-get install php5-gd php5-curl
```

**Notice: PHP version should be greater than 5.3.5, since some users of lower versions reported us issues due to non-existent functions (that Jappix uses).**

If you get a 500 error while accessing Jappix, try to install this (CentOS users need this):

```bash
yum install php-mbstring
service httpd restart
```

PHP on Gentoo needs to be built with the USE flags *gd* and *hash* enabled.
If they're not enabled yet, it is recommended to enable them on a per package basis by adding them to ```/etc/portage/package.use``` using the following command, then rebuild dev-lang/php:

```bash
echo "dev-lang/php gd hash" >> /etc/portage/package.use
emerge -avuDN dev-lang/php
```

## Protect your folders!

Since Jappix exposes its storage folders to the Web, you may want to prevent anyone from accessing their content.

If you Apache server already accepts .htaccess rules, you're done (Jappix comes with .htaccess files in sensitive folders to lock access).

If you are running NGINX, add the following configuration to your server rule:

```
location ~ /(app|i18n|log|test|tmp|tools)/ {
    deny all;
}
```

## You're done!

That's it, now you can restart your **Apache** server with this command:
```bash
/etc/init.d/apache2 restart
```
Or your **lighttpd** server:
```bash
/etc/init.d/lighttpd restart
```

Or your **nginx** server:
```bash
/etc/init.d/nginx restart
```