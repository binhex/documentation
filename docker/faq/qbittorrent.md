# qBittorrent FAQ

## FAQ 1. Slow download speeds

Q. My download/upload speeds are low when connected to the VPN tunnel. What could be the cause of this?

There are multiple potential causes for low speeds. Here is a list of the qBittorrent specific ones:

- Use TCP - There have been reports of significant speed increases by setting 'Peer connection protocol' to 'TCP'. This can be achieved by going to 'Options' in the qBittorrent Web UI, then select 'Connection' tab and then set 'Peer connection protocol' to 'TCP' and click on 'save at the bottom'.

- For general tips on improving speed for the Bittorrent protocol see [Bittorrent FAQ's](https://github.com/binhex/documentation/blob/master/docker/faq/bittorrent.md#faq-1-slow-download-speeds)
