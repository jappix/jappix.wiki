# Login with an external form

You can use our external login feature (introduced in 0.9.2) to implement an external login form. We provide a secure and clean way to do this.

## URL basics

An external login URL contains 2 required parameters:
* The username or JID (u)
* The password (q)

It contains also another optional parameter:
* Hide user credentials once saved (h)

Here are two URL examples:

`https://jappix.com/?u=user1@server.tld&q=my_amazing_password`

`https://jappix.com/?u=user2@server.tld&q=my_wonderful_password&h=1`

The first example will login user1@server.tld to Jappix, saving his credentials for later access (with no parameter in the URL), but will not hide his credentials in the URL. This is not really secure.

The second example will login user2@server.tld to Jappix, also saving his credentials for later access, but is much more secure. Once Jappix will get these credentials saved in the local database, it will redirect the user to a clean URL without any of these parameters. The user will then get a clean URL like:

`https://jappix.com/`


## Form HTML code

Here is a form HTML code example that you can implement in your website to use the external login form (it will hide user credentials):

```html
<form method="get" action="https://jappix.com/">
	<label>Username <input type="text" name="u" placeholder="user@server.tld" required="" /></label><br />
	<label>Password <input type="password" name="q" required="" /></label><br />
	
	<input type="hidden" name="h" value="1" />
	<input type="submit" value="Login" />
</form>
```