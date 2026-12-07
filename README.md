# Cloudflare Resolver

A single-page PHP tool that takes a domain name and performs DNS `A`-record
lookups for the apex plus a list of common subdomains, printing the IP each one
resolves to. It is a DNS reconnaissance helper of the kind used to spot hosts
that resolve directly to an origin server rather than to a CDN/WAF front.

## What it does

The form posts a hostname; `gethostbyname()` is then called for the domain and
for a fixed set of common subdomain prefixes:

```
(apex) ftp mail direct direct-connect cpanel forum blog
m dev webmail record ssl dns help
```

Each name and its resolved IP are echoed back on the page. Input is passed
through `htmlspecialchars()` before display.

## Files

| File | Purpose |
|---|---|
| `index.php` | The form and the lookup logic |
| `style.css` | Page styling (includes `animate.css`-style classes) |
| `CloudFlare1.png` | Header image |
| `faviico.ico` | Favicon |

## Running

Serve the folder with any PHP-enabled web server:

```sh
php -S localhost:8000
# then open http://localhost:8000/
```

Enter a hostname and submit to see the resolved IPs.

## Note

This performs ordinary public DNS lookups — nothing more. Only run DNS
reconnaissance against domains you own or are explicitly authorised to assess.
