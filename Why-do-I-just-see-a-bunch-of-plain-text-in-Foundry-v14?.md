# The problem

Foundry v14.361 introduced a change that breaks Tabula Mensa.

Specifically, this release changed how the Foundry server handles HTML files. In the past, Foundry would serve HTML files correctly. Now, it instructs browsers to interpret HTML in module directories as plain text. This means that Tabula Mensa's character sheet cannot be rendered.

This change was supposedly made to improve security, but that claim feels a bit ridiculous to me. Modules already have complete and unrestricted access to your world's full javascript environment, and there's nothing an HTML page can do that a standard module can't. 

Whatever the intention, the effect is clear: Foundry wants modules to work inside their standard game client and nowhere else. This move gives Foundry more control over their commercial ecosystem at the expense of what end users can do with the software they purchased.

The good news is that this limitation is relatively easy to fix.

# Solution 1: Use a reverse proxy

A "reverse proxy" is a program that sits between Foundry and your users. It can override the change made in v14.361, telling browsers to again interpret html correctly.

One of the simpler reverse proxy you can set up is a program called Caddy.
https://caddyserver.com/docs/install

## Setup

### Windows 10/11:
Install caddy by opening up a command prompt (cmd.exe) and running winget:
```bash
winget install -e --id CaddyServer.Caddy
```

### MacOS:
Setup the homebrew package manager (you can skip this step if you know you have it already):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Install caddy:
```bash
brew install caddy
```

## Using Caddy

Once we've got caddy installed, we need to tell it how to behave. For that, we need to create a file named `Caddyfile` with the following content. Create this file wherever you want.
```caddy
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

Finally, go to the directory where you created `Caddyfile` and run the command:
```bash
caddy run
```

Your server should be running. Now, all you need to do is give your players the new url location. It should be exactly the same as what you were sending before, but change the port (30000) to the new reverse proxy port (30030). 

Everything should work exactly the same as before, except html pages will continue to be delivered properly.


# Solution 2: Patch Foundry VTT

Another approach is to patch Foundry's server handling directly. This avoids the need for a separate program, but it will need to be replaced each time you update Foundry to a new version.

The file we need to edit is `express.mjs`, which is located inside the Foundry applications directory, under `resources/app/dist/server/`. (On MacOS, you'll have to right click on the .app file and select "Show Package Contents" to see this directory.)

## v14.363, v14.364
Search and find this command:

```javascript
static#n(e,s){const t=mime.lookup(s.replace(/[\s.]+$/,""));"text/html"!==t&&"application/xhtml+xml"!==t||(logger.debug(`Serving ${s} with a Content-Type of "text/plain"`),e.contentType("text/plain"))}
```

...and replace it with this:

```javascript
static#n(e,s){}
```

This removes the content type conversion completely, allowing HTML to be interpreted correctly again.

# Solution 3: Cloudflare worker

This is the simplest and cleanest solution, but it requires you to have own domain name with cloudflare. Create a worker attached to your whole domain or the `/modules/tablemate/index.html` path. Use code like this:

```javascript
export default {
  async fetch(request) {
    const response = await fetch(request)
    const url = new URL(request.url)

    if (!url.pathname.endsWith('.html')) {
      return response
    }

    const newResponse = new Response(response.body, response)
    newResponse.headers.set('Content-Type', 'text/html; charset=utf-8')
    return newResponse
  }
}
```