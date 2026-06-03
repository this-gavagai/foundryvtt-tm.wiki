# The problem

Foundry v14.361 introduced a change that breaks Tabula Mensa.

Specifically, this release changed how the Foundry server handles HTML files. Tabula Mensa works by including an HTML page that can be accessed directly by your browser. In the past, that file would show up and render correctly. Now, the Foundry server instructs your browser to interpret Tabula Mensa not as HTML but as plain text.

This change was ostensibly made to improve security. That claim feels a bit ridiculous to me. Modules already have complete and unrestricted access to your world's full javascript environment, and there's nothing an HTML page can do that a standard module can't. But, whatever the intention, the effect is clear: Foundry wants modules to work inside their standard game client and nowhere else. This move gives Foundry more control over their commercial ecosystem at the expense of what end users can do with the software they purchased.

# The solution

The good news is that this limitation is relatively easy to fix. How to fix it depends on how you use Foundry:

(To be continued)

## Self-hosted at home

...use a cloudflare tunnel

## Commercial server like Forge, Molten, etc.

...use a cloudflare worker on a domain pointing to your commercial server

## Self-hosted on a private server

...set nginx or whatever proxy you're using to manually override content-type headers.