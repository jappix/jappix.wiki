# File get API

Jappix comes with a flexible API to get optimized files for including them in the DOM (in the Jappix app).

This page will help you understand it, if you want to do some modifications on the code, like changing the Jappix background image.

A file get API URL looks like this, from the base of your Jappix installation: _./php/get.php?h=d41d8cd98f00b204e9800998ecf8427e&t=css&g=desktop.xml_

Let's understand it! In that URL, there are three "parts":

* **The hash (h)**: it's the Jappix version MD5 hash _[OPTIONAL]_;
* **The lang (l)**: it's the user language (only useful for JS files) _[OPTIONAL]_;
* **The type (t)**: it's the folder in which the file to get is located, like "css", "js", "img" and so on _[REQUIRED]_;
* **The group (g)**: it's a XML file which contains the list of the files to load. It's really useful to make the URL shorter and not to broke some configurations _[REQUIRED IF NO FILE(S)]_;
* **The file(s)**: it's the file(s) you want to get, located in the given folder (see above). If there are more than one file, separe them with "~" (packed in the same order you write them) _[REQUIRED IF NO GROUP]_

Please remind not naming your files with "~"! When you'll call them with the API, it will not work correctly!

Here's an example with multiple files: _./php/get.php?h=d41d8cd98f00b204e9800998ecf8427e&l=en&t=js&f=jquery.js~jsjac.js~home.js_. With this URL, I ask the server to pack me jQuery, JSJaC and the Homepage JS file, all located in the "js" folder. It's really usefull to decrease the total number of HTTP requests when loading the application!

Please note that, if the _DEVELOPER_MODE_ is set to "off", the file get API will put far-away expirity dates, will compress the file and minify it. It's really interesting to optimize a Jappix installation in production!

If you want to know why do we use a hash in our requests, it's because if we put far-away expirity dates and we update Jappix, the file URL does not change, so that the web browser will not update the new version file and will keep running old code with a new DOM! Thanks to our method, everything is running well!
