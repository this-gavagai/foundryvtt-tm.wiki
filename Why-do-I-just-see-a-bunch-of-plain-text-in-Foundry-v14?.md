# The problem

Foundry v14.361 introduced a change that breaks Tabula Mensa.

Specifically, this release changed how the Foundry server handles HTML files. In the past, Foundry would serve HTML files correctly. Now, it instructs browsers to interpret HTML in module directories as plain text. This means that Tabula Mensa's character sheet cannot be rendered.

This change was supposedly made to improve security, but that claim feels a bit ridiculous to me. Modules already have complete and unrestricted access to your world's full javascript environment, and there's nothing an HTML page can do that a standard module can't. 

Whatever the intention, the effect is clear: Foundry wants modules to work inside their standard game client and nowhere else. This move gives Foundry more control over their commercial ecosystem at the expense of what end users can do with the software they purchased.

# The solution

The good news is that this limitation is relatively easy to fix.

A "reverse proxy" is a program that sits between Foundry and your users. It can override the change made in v14.361, telling browsers to again interpret html as more than just plaint ext.

One of the simpler reverse proxy you can set up is a program called Caddy.
https://caddyserver.com/docs/install

To configure caddy, we need to create a file named `Caddyfile` with the following content:
```
:30030 {
	@tablemate path /modules/tablemate/index.html
	handle @tablemate {
		reverse_proxy localhost:30000 {
			header_down Content-Type "text/html; charset=utf-8"
		}
	}
	handle {
		reverse_proxy localhost:30000
	}
}
```


