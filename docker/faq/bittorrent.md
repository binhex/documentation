# Bittorrent FAQ

## FAQ 1. Slow download speeds

Q. My download/upload speeds are low when connected to the VPN tunnel. What could be the cause of this?

There are multiple potential causes for low speeds. Here is a list of the common ones:

- There are specific tweaks you can make to Deluge and qBittorrent to improve speeds, these can result in dramatic changes:

  - For Deluge specific speed improvements see [Deluge FAQ's](https://github.com/binhex/documentation/blob/master/docker/faq/deluge.md#faq-1-slow-download-speeds)

  - For qBittorrent specific speed improvements see [qBittorrent FAQ's](https://github.com/binhex/documentation/blob/master/docker/faq/qbittorrent.md#faq-1-slow-download-speeds)

- Incoming port not defined correctly - This is the main cause of low speeds. If you want to maintain high upload/download rates, then you MUST have a working incoming port. If you are using PIA as your VPN provider, then this will be done for you automatically, as long as you are connected to an endpoint that supports port forwarding (see list below) AND STRICT_PORT_FORWARD is set to "yes". If you are using another VPN provider, then you will need to find out if your VPN provider supports port forwarding and what mechanism they use to allocate the port, and finally configure the application to use the port.
PIA endpoints that support port forwarding (incoming port) can be seen in the log file /config/supervisord.log

- Upload rate set too high/unlimited - Failure to correctly define your upload speed will mean your connection will be choked, resulting in low download speeds. The solution to this is to define your upload rate as about 3/4 of your theoretical maximum upload rate (keeping in mind this is defined in Bytes (big B) NOT bits (small b)).

- VPN endpoint has low bandwidth - Not all VPN endpoints are equal; some will have larger allocations of bandwidth than others. You will need to check with your VPN provider to identify which are the faster endpoints and connect to one of these.

- Highly fragmented disk - If your disk has a lot of fragmentation, then speeds can be low due to the significantly reduced I/O that a fragmented disk can cause. This can be fixed by performing a disk defrag to optimize the disk.

- Name resolution not working - Ensure you have working name resolution, you must keep in mind that your ISP's name servers will most probably block name resolution for everything that doesn't have a source IP address owned by them. Thus, when the VPN tunnel is established, name resolution will most likely fail if you're using your ISP's name servers (as your source IP will be different), and this will result in low speeds. The fix for this is to use name servers which permit usage from ANY source IP, such as Google or FreeDNS.

- Writing incomplete/partial downloads directly to the Unraid array - Unraid writes to the array are normally slow, typically being in the range 20MB/s to 50MB/s depending on hardware. Due to this low write speed, you may see issues when a torrent client attempts to write incomplete/partial downloads directly to the array, especially when multiple writes from different downloads are in progress. The fix is to write to a cache drive (preferably SSD) or use the 'Unassigned Devices' plugin to connect to a single drive (again preferably SSD) - see below for details on this.

- There have been reports from users that using an Unraid mirrored cache pool (has to be BTRFS currently) causes yo-yo download speeds and/or timeouts to the download daemon (seen with rTorrentVPN). There is currently no fix to this other than to break the mirror and use a single cache drive. The alternative method is to use the Unraid plugin 'Unassigned Devices' and mount an external drive and use this to store incomplete/completed downloads on. The other point to mention is that XFS seems to be a more efficient and stable filesystem in comparison to BTRFS (at this time), so if you do split your cache pool it may be worth taking the opportunity to switch to XFS, as you will need to format in any case after the mirror split.

- Consumer grade routers are notoriously underpowered with slow processors and very little RAM. This can result in low or fluctuating download/upload speeds. This is particularly true when torrenting, as this causes a heavy burden on the router due to multiple (sometimes hundreds) of connections from peers. The solution to this is either simply swap out the router with something more powerful (such as a pfSense box) or reduce the number of connections, either globally or per torrent in the torrent client.

- Realtek NICs - If you have a Realtek NIC in your custom built router (e.g. pfSense), then this can cause intermittent yo-yo dl/ul speeds, or even cause a complete internet outage when torrenting. This is due to poor driver support by Realtek. The advice in this case is to replace the NIC with an Intel card.
