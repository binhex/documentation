# Archiving the binhex VPN Docker images

Hi all, this is the announcement I have been putting off for a while, so I will
keep it short and honest.

I am archiving the binhex VPN Docker images, and I want to explain why, what
happens to the images you are already running, and how you can keep a VPN setup
going if you still want one. The short version: the images are being retired,
but you are not left without options, and my recommendation is at the bottom of
this document.

## Why am I archiving these images?

Four reasons, the biggest one first.

- **The code has grown organically and I am not happy with it.** These images,
  and the scripts that build them, were added to over years, one fix on top of
  another. Some of it is workarounds that made sense at the time and are still
  sitting there, and some of it is just not pleasant code to read anymore. It is
  not a code base I am proud of, and it is harder to manage and maintain in its
  current state than it should be. Doing it properly would mean a rebuild rather
  than another patch, and that is not a job I can take on alongside everything
  else. I would rather stop here than keep bolting things onto it.
- **Time.** These images take a lot of my free time to keep alive. Every VPN
  provider change, every new provider feature, every base image rebuild turns
  into hours of testing across OpenVPN, WireGuard, port forwarding and the app
  itself. I no longer have that time to give, and I would rather stop than let
  the images rot and quietly break for people.
- **Support load.** The support side is the bigger part. VPN problems are rarely
  obvious from a log line, so every report is a conversation, and the volume has
  been growing rather than shrinking.
- **Complexity and a moving target.** A VPN image has to hold together a lot of
  moving parts: provider infrastructure, server lists, port forwarding APIs,
  kill switch rules, DNS, and the app on top. The providers are forever changing
  their infrastructure, endpoints, credentials formats and port forwarding
  behaviour. Keeping up with all of it, across several images, is a treadmill
  that never stops. Given the choice between doing it badly and stepping off, I
  am stepping off.

I want to be clear that this is not a reaction to any single problem or person.
The images have done well for a long time. This is me running out of road, not
me being unhappy with the project.

## What happens next

- **The GitHub repositories will be archived.** They become read only. You can
  still read the code, clone it and fork it, but you cannot open a new issue,
  comment on one, or send a pull request. Anything outstanding at that point
  stays open, unanswered.
- **No more updates.** No bug fixes, no base image rebuilds, no provider fixes,
  no new tags. Whatever is published at the point of archiving is the final
  state of these images.
- **The images will not disappear overnight.** They stay available for a while,
  so existing setups keep working and you have time to move.
- **The images will be removed on 1 March 2027.** I do not want to leave old,
  unpatched images sitting in a registry for people to pull and deploy, because
  an image that nobody updates becomes a security problem, and that is worse
  than an image that is gone. Please treat that as a deadline, not a suggestion.
- **My non VPN images carry on as normal.** deluge, qbittorrent, sabnzbd and the
  rest of the non VPN image family stay supported and updated exactly as they
  are now. They are simpler, they are stable, and they are the reason I can keep
  going with those while I stop the VPN side.

If you are running one of the VPN images right now, it will keep running. But it
will not be updated from here on, so please plan to move before 1 March 2027.

## Still want a VPN? Your four options

You have four realistic ways to keep a VPN in front of your download client.
Here is how they compare in practice.

| Option | What it is | Notes |
| --- | --- | --- |
| Gluetun (recommended) | A separate container that owns the VPN, and your app containers run inside its network | Reliable but can be a challenge to configure |
| Unraid built in WireGuard | Unraid's own VPN manager, tunnels selected containers | Easy to set up for Unraid users, however it does not support dynamic incoming port assignment at present |
| Router level VPN | The router does the VPN, devices behind it use it | Most control but requires advanced router configuration |
| hotio VPN images | The VPN is built into the same container as the app | Closest to what my images did, maintained by hotio; WireGuard only |

### Option 1: Gluetun (recommended)

See [Gluetun guide here](https://github.com/binhex/documentation/blob/master/docker/guides/gluetun.md)

### Option 2: Unraid built in WireGuard

Unraid has its own VPN support and it can tunnel selected containers without any
extra container. I know this exists and I know people use it happily, but I have
never run it myself, so treat the below as a pointer rather than a guide I have
tested:

1. Get a WireGuard configuration file from your VPN provider.
2. Import it in Unraid under **Settings -> VPN Manager**.
3. Set that peer's access type to **VPN tunneled access for Docker**.
4. Activate the tunnel interface, for example `wg0`.
5. Edit your container and set **Network Type** to `Custom: wg0` (the name of the
   tunnel interface you just activated).

The official docs are here and are worth reading before you start, they cover
the routing and NAT details:
<https://docs.unraid.net/unraid-os/system-administration/secure-your-server/secure-your-outgoing-comms/>

The one thing this option does not give you is an incoming port, which torrents
want. A community user script closes that gap for providers that support
NAT-PMP:

<https://github.com/sombreserotonin/p2p-port-forward>

It runs as an Unraid User Script and keeps a NAT-PMP port forward open for your
torrent client behind the built-in WireGuard tunnel. It needs Unraid 6.12 or
later and a provider that does NAT-PMP; the author has tested ProtonVPN, and PIA
is not covered. It is not mine and I have not run it, so support for it goes to
its author.

### Option 3: Router level VPN

The last option is to do the VPN on the router instead of on the server, for
example with pfSense, OPNsense, OpenWrt or one of the routers that has VPN
client support built in. Your containers then just use the network as normal and
the router decides what goes through the tunnel.

I have never used this, so I am not going to invent steps for it. In general you
want a kill switch on the router and you want to be careful about which devices
or IPs are routed through the tunnel, otherwise everything behind the router
goes through your provider, including things that will complain about it.

### Option 4: hotio VPN images

If you would rather keep the VPN inside the same container as the app, which is
what my images did, hotio publishes images built that way. qBittorrent, Deluge
and SABnzbd all include VPN support in the image itself, so moving to one of
these is closer to the setup you already have than moving to gluetun.

The VPN side is WireGuard only. ProtonVPN and PIA are handled for you, including
retrieving the incoming port, and any other provider works with a `wg0.conf`
placed in `/config/wireguard`. LAN access is controlled with `VPN_LAN_NETWORK`
and the incoming port with `VPN_AUTO_PORT_FORWARD`.

The variable list takes a bit of reading, so start here:
<https://hotio.dev/containers/base/>

hotio maintains these images, so support for them is his, not mine. I have not
run them myself, so treat this as a pointer rather than a guide I have tested.

## A few last words

If you are unsure where to start, start with gluetun and a single app, for
example qBittorrent, and get one tunnel working before you move anything else.
That is what I did and it was genuinely painless.

A few practical notes:

- **Gluetun support is not mine.** For anything to do with the tunnel itself,
  provider variables, port forwarding or routing, gluetun's wiki and issue
  tracker are the right place. My non VPN images keep their normal support.
- **Your app data is fine.** The non VPN images use the same config and data
  layout, so a move is usually just a network change and a container swap.
- **Do not leave the VPN images running indefinitely.** They will not be updated
  from here, and they will be removed on 1 March 2027.

Thank you to everyone who used these images, reported bugs, sent logs, and put
up with the long gaps between releases. It has been a genuinely fun project, and
the reason I am stopping is simply that I would rather end it properly than let
it quietly fall apart.

## Where to get support

The non VPN images keep their own support threads on the Unraid forums, and
there is one for my gluetun template as well:

- **deluge** - [support thread](https://forums.unraid.net/topic/44117-support-binhex-deluge/)
- **qbittorrent** - [support thread](https://forums.unraid.net/topic/192161-support-binhex-qbittorrent/)
- **sabnzbd** - [support thread](https://forums.unraid.net/topic/44118-support-binhex-sabnzbd)
- **gluetun** - [support thread](https://forums.unraid.net/topic/201502-support-binhex-gluetun-template)
  (Template support only).
