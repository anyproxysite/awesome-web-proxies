# Awesome Web Proxies

A curated list of **browser-based web proxies**: services that open a website inside your browser tab through their own server, with nothing to install. Plus open-source engines for running your own, tools to check what a site sees, and background reading.

Maintained by [AnyProxy](https://anyproxy.site), which is also listed here. Entries are factual; status and Cloudflare results come from our [monthly free web proxy test](https://github.com/anyproxysite/free-web-proxy-test), where every screenshot is public. Corrections and additions are welcome by pull request.

**Web proxy or VPN?** A web proxy covers the one tab you open through it and needs no install. A VPN covers the whole device and needs an app. Neither makes you anonymous on its own.

## Contents

- [Hosted web proxies](#hosted-web-proxies)
- [Open-source web proxy engines](#open-source-web-proxy-engines)
- [Browser add-ons and shortcuts](#browser-add-ons-and-shortcuts)
- [Check what a site sees](#check-what-a-site-sees)
- [Tests and reading](#tests-and-reading)

## Hosted web proxies

Results in brackets are from the [November 2026 test, re-run 27 Nov](https://anyproxy.site/free-web-proxy-test/): 10 sites, 5 behind Cloudflare's bot check, 40 seconds each.

- [AnyProxy](https://anyproxy.site) - Free web proxy with its own rewriting engine; opens Cloudflare-protected sites that other free proxies stop at. Free regions Singapore, Frankfurt, Virginia; Pro adds Tokyo and Los Angeles. Extension for Chrome and Edge. Public [status page](https://status.anyproxy.site) with live region uptime, per-site checks and a changelog. (10/10)
- [CroxyProxy](https://www.croxyproxy.com) - Long-running free web proxy with video support; ad-supported. Shares an engine with BlockAway and Proxyium. (3/10)
- [BlockAway](https://www.blockaway.net) - Free web proxy with European and American servers; ad-supported, premium tier available. (3/10)
- [Proxyium](https://proxyium.com) - Free web proxy with a simple interface. (3/10)
- [ProxySite](https://www.proxysite.com) - Free web proxy with several numbered US and EU servers. (3/10)
- [4everproxy](https://www.4everproxy.com) - Free web proxy with options to strip scripts and cookies. (3/10)
- [Hide.me free proxy](https://hide.me/en/proxy) - Free web proxy from the hide.me VPN provider; some sites are refused with "This site can't be proxied". (2/10)

## Open-source web proxy engines

For running your own web proxy on a server you control.

- [Scramjet](https://github.com/MercuryWorkshop/scramjet) - Service-worker based web proxy engine from Mercury Workshop.
- [Ultraviolet](https://github.com/titaniumnetwork-dev/Ultraviolet) - Service-worker based web proxy engine (repository archived).
- [Rammerhead](https://github.com/binary-person/rammerhead) - Web proxy built on testcafe-hammerhead, with session support.
- [php-proxy-app](https://github.com/Athlon1600/php-proxy-app) - Web proxy application for PHP hosting.
- [miniProxy](https://github.com/joshdick/miniProxy) - Single-file PHP web proxy (unmaintained, archived).

## Browser add-ons and shortcuts

- [AnyProxy extension](https://github.com/anyproxysite/anyproxy-extension) - Open the current site or any URL through AnyProxy from the toolbar or right-click menu.
- [Open with AnyProxy](https://github.com/anyproxysite/open-with-anyproxy) - Bookmarklet and userscript that open the current page through AnyProxy; no extension needed.

## Check what a site sees

- [WHOER](https://whoer.com) - IP address, location and browser details as a website sees them.
- [BrowserLeaks](https://browserleaks.com) - Detailed browser fingerprint and WebRTC leak tests.
- [ipleak.net](https://ipleak.net) - IP, DNS and WebRTC leak check.

## Tests and reading

- [Free web proxy test](https://github.com/anyproxysite/free-web-proxy-test) - Monthly, repeatable test of free web proxies on the same 10 sites, with every screenshot and the script.
- [Proxy server (Wikipedia)](https://en.wikipedia.org/wiki/Proxy_server) - How proxy servers work, types and uses.
- [Why web proxies get stuck on Cloudflare's "Just a moment"](https://anyproxy.site/blog/why-web-proxies-get-stuck-on-cloudflare-just-a-moment/) - What the check looks for and why most proxies fail it.

## Contributing

Open a pull request. For hosted proxies, include a link and one factual line; we add test results after the next monthly run. Paid placement is not accepted.

## License

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)
