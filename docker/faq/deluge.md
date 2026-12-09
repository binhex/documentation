# Deluge FAQ

## FAQ 1. Slow download speeds

Q. My download/upload speeds are low when connected to the VPN tunnel. What could be the cause of this?

There are multiple potential causes for low speeds. Here is a list of the Deluge specific ones:

- Disable in/out uTP - There have been reports of significant speed increases by disabling uTP. This can be achieved by installing the Deluge plugin 'itconfig'. Once installed, make sure to disable both 'enable_incoming_utp' and 'enable_outgoing_utp', then restart the container.

- Rate limit overhead enabled - If the option in the Deluge Web UI in the "Bandwidth" section labelled "Rate limit IP overhead" is ticked, this can result in low speeds. Please untick this option.

- For general tips on improving speed for the Bittorrent protocol see [Bittorrent FAQ's](https://github.com/binhex/documentation/blob/master/docker/faq/bittorrent.md#faq-1-slow-download-speeds)
