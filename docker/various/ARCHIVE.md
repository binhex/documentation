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

This is what I moved to myself, and it is what I would try first. Gluetun is a
small, well maintained container that connects to your VPN provider and provides
a network for other containers to live in. Your app container then has no VPN
code in it at all, it just borrows gluetun's network, and if the VPN drops,
gluetun's firewall stops the app from leaking out.

It also solves the thing that made the VPN images complicated: your app stays
the plain, supported, non VPN binhex image, and the VPN becomes someone else's
problem, specifically gluetun's, and gluetun is actively maintained.

Nice side effect: most providers only give you one forwarded port per tunnel, so
the cleanest pattern is **one gluetun container per app**. That is exactly what I
do, I have a separate gluetun container for each app that needs its own VPN
connection and forwarded port.

#### ProtonVPN: one key per tunnel

If you run more than one gluetun container on ProtonVPN over WireGuard, **each
container needs its own WireGuard private key**. One key is one connection, so
two tunnels sharing a key fight over it, and what you see is both containers
disconnecting and restarting over and over. It is an easy one to miss because a
single tunnel works perfectly with the first key you make.

To create a key for each tunnel:

1. Log in and go to <https://account.protonvpn.com/downloads>.
2. Select WireGuard and set the toggles to what you want (platform, NetShield,
   VPN Accelerator and so on), because those settings are baked into the
   generated config.
3. Expand the country you want, pick a server, and click **Create**. Pick a
   **different server for each tunnel**, so each one is a genuinely separate
   connection and not several keys pointed at the same endpoint.
4. Open the generated config and copy the `PrivateKey` line into
   `WIREGUARD_PRIVATE_KEY` on that gluetun container.
5. Repeat for as many tunnels as you need, one key and one server per tunnel,
   and keep a note of which key belongs to which container.

#### What you need before you start

1. A VPN provider account that supports port forwarding if you want incoming
   connections (useful for torrents). PIA, ProtonVPN and PureVPN all do.
2. Your provider credentials:
   - **ProtonVPN (WireGuard, what I use):** a WireGuard private key. Generate a
     WireGuard config in your ProtonVPN account and copy the `PrivateKey` line.
   - **PIA (OpenVPN):** your PIA username (looks like `p1234567`) and password.
   - **AirVPN (WireGuard):** a WireGuard private key from your AirVPN client area.
3. Your LAN subnet in CIDR form, for example `192.168.1.0/24`, covered in the
   next section if you are not sure how to work that out.
4. The non VPN version of your app image. These are drop in replacements:
   `arch-delugevpn` becomes `arch-deluge`, `arch-qbittorrentvpn` becomes
   `arch-qbittorrent`, `arch-sabnzbdvpn` becomes `arch-sabnzbd`.

Gluetun's full provider list and the exact variable names for each one are in
its wiki: <https://github.com/qdm12/gluetun-wiki>

#### What is my LAN subnet?

This is the bit most people trip over. Gluetun blocks access to private networks
by default, which is a good thing, but it means it cannot reach back into your own
network until you tell it which network that is. That is what
`FIREWALL_OUTBOUND_SUBNETS` is for, and it wants a **subnet in CIDR notation**,
which is not the same thing as your IP address.

You need two numbers from any machine on your LAN: its IP address and its subnet
mask. Then you combine them into one network value.

**Windows**, run `ipconfig` and read these two lines:

```text
IPv4 Address. . . . . . . . . . . : 192.168.1.10
Subnet Mask . . . . . . . . . . . : 255.255.255.0
```

**Linux, Unraid or macOS**, run `ifconfig` and look for `inet` and `netmask`:

```text
inet 192.168.1.10  netmask 255.255.255.0
```

macOS shows the netmask in hex, for example `netmask 0xffffff00`, which is the
same thing as `255.255.255.0`.

In both cases the IP is `192.168.1.10` and the subnet mask is `255.255.255.0`,
which is a `/24`. Take the first three numbers of the IP and put `/24` on the end,
and you have `192.168.1.0/24`, which is the value you want:

```bash
FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24
```

Nearly every home network is one of these two:

| Subnet mask | Prefix | What you enter |
| --- | --- | --- |
| `255.255.255.0` | `/24` | first three numbers of your IP, then `.0/24`, e.g. `192.168.1.0/24` |
| `255.255.0.0` | `/16` | first two numbers of your IP, then `.0.0/16`, e.g. `192.168.0.0/16` |

If your mask is something else, put your IP address and subnet mask into an
online CIDR calculator such as <http://www.subnet-calculator.com/cidr.php> and
copy the network value it gives you. Some tools show the prefix already, for
example `inet 192.168.1.10/24`, in which case the value you want is the same
first three numbers with `.0/24` on the end.

If you have more than one LAN, separate the values with a comma:

```bash
FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24,192.168.2.0/24
```

#### Unraid users (templates)

1. Install **my** gluetun template, `binhex-official-gluetun`, from Community
   Applications (search for `gluetun` and pick the one by binhex). Name the
   container after the app it will serve, for example `gluetun-qbittorrent`.

   Please use my template rather than one built by somebody else. Mine carries
   the current environment variables, including `VPN_PORT_FORWARDING`,
   `HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE` and the rest of the control server
   settings that the automatic incoming port setup depends on. A third party
   gluetun template may be missing those, and then the port forwarding side will
   simply not work.
2. Fill in the gluetun template. This is the bare minimum that matters:
   - **Path: /gluetun** set it to somewhere on your cache, for example
     `/mnt/cache/appdata/config/gluetun-qbittorrent`.
   - **VPN_SERVICE_PROVIDER** `protonvpn`, `private internet access`, `airvpn`
     and so on.
   - **VPN_TYPE** `wireguard` for ProtonVPN and AirVPN, `openvpn` for PIA.
   - **Credentials** for your provider, see the list above.
   - **SERVER_COUNTRIES** a country you want to exit from, for example
     `Netherlands`. Leave the city, region and hostname fields blank unless you
     need them.
   - **FIREWALL_OUTBOUND_SUBNETS** your LAN subnet in CIDR form, for example
     `192.168.1.0/24`, see "What is my LAN subnet?" above. Without this,
     containers inside the tunnel cannot reach your other machines.
   - **VPN_PORT_FORWARDING** set to `on` if you want incoming connections.
     Skip it if you do not.
   - Leave **Extra Parameters** as the template gives it. It already contains
     `--cap-add=NET_ADMIN --device /dev/net/tun:/dev/net/tun`, which gluetun
     needs to create the tunnel.
3. Add the app's WebUI port to the **gluetun** template, not to the app. For
   example a port mapping of `8080` to `8080` for qBittorrent's WebUI, or `8112`
   to `8112` for Deluge. Once the app sits inside gluetun's network, gluetun owns
   all the published ports.
4. If you want the app to pick up the forwarded port automatically (see the
   next section), also set on the gluetun template:
   - **HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE** set to
     `{"auth":"basic","username":"admin","password":"<password>"}`
   - Keep the control server **container** port at `8000`. The host side of
     that mapping can be anything that is free, for example `8001`, because the
     app talks to gluetun internally and always uses `8000`.
5. Now edit the app container, for example `binhex-qbittorrent`:
   - **Network Type** change it to `Container` and enter the gluetun container
     name, for example `gluetun-qbittorrent`.
   - **Remove the app's own port mappings.** They are no longer used, because
     the ports now live on gluetun.
   - **GLUETUN_INCOMING_PORT** set to `yes` if you enabled port forwarding.
   - **GLUETUN_CONTROL_SERVER_PORT** set to `8000`.
   - **GLUETUN_CONTROL_SERVER_USERNAME** set to the username from the gluetun
     auth role, for example `admin`.
   - **GLUETUN_CONTROL_SERVER_PASSWORD** set to the password from the gluetun
     auth role.
6. Start the gluetun container first, watch its log until it reports it is
   connected and shows your VPN public IP, then start the app.

#### Non-Unraid users (docker run)

Same idea, two commands. This is ProtonVPN over WireGuard with a qBittorrent
WebUI on port 8080, adjust to taste:

```bash
docker run -d \
    --name=gluetun \
    --cap-add=NET_ADMIN \
    --device=/dev/net/tun:/dev/net/tun \
    --restart=unless-stopped \
    -p 8080:8080 \
    -p 8000:8000 \
    -v /path/to/gluetun:/gluetun \
    -e VPN_SERVICE_PROVIDER=protonvpn \
    -e VPN_TYPE=wireguard \
    -e WIREGUARD_PRIVATE_KEY=<your-wireguard-private-key> \
    -e SERVER_COUNTRIES=Netherlands \
    -e FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24 \
    -e VPN_PORT_FORWARDING=on \
    -e HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE='{"auth":"basic","username":"admin","password":"<password>"}' \
    qmcgaw/gluetun
```

Then the app, with no VPN settings and no published ports of its own:

```bash
docker run -d \
    --name=qbittorrent \
    --network=container:gluetun \
    -v /path/to/data:/data \
    -v /path/to/config:/config \
    -v /etc/localtime:/etc/localtime:ro \
    -e GLUETUN_INCOMING_PORT=yes \
    -e GLUETUN_CONTROL_SERVER_PORT=8000 \
    -e GLUETUN_CONTROL_SERVER_USERNAME=admin \
    -e GLUETUN_CONTROL_SERVER_PASSWORD=<password> \
    -e WEBUI_PORT=8080 \
    -e PUID=0 \
    -e PGID=0 \
    binhex/arch-qbittorrent
```

Two things that catch people out here:

- **The app must not publish ports itself.** `--network=container:gluetun` means
  the app shares gluetun's network, so the port mapping belongs on gluetun. That
  is why the example above has `-p 8080:8080` on gluetun and none on the app.
- **The control server port is the container port**, `8000`, not whatever port
  you might have published on the host. The app is inside gluetun's network, so
  it talks to gluetun's control server locally.

#### Making the forwarded port work (torrents)

Incoming connections make torrenting much healthier, and with gluetun this is
automatic if you wire it up:

1. On the **gluetun** container set `VPN_PORT_FORWARDING=on`. That is it for
   providers that support it.
2. On the **app** container set `GLUETUN_INCOMING_PORT=yes`, plus the control
   server port, username and password, so the app can ask gluetun which port it
   was given and set itself to listen on it.
3. If you use **PIA**, also set `PORT_FORWARD_ONLY=on` on the gluetun container
   so it only picks servers that actually support port forwarding.

On the app side you do not have to type the port in anywhere, because my non VPN
images for **qbittorrent**, **deluge**, **slskd** and **nicotineplus** ship a
`portset.sh` script that does it for you. On start up it asks the gluetun control
server which port your tunnel was given, and then launches the app listening on
that port. So the whole app side is just `GLUETUN_INCOMING_PORT=yes` plus the
control server port, username and password matching the gluetun container, and
`portset.sh` handles the rest. The port is applied when the app starts, so if the
tunnel later reconnects and your provider hands you a different port, restart the
app container to pick the new one up.

If you do not care about incoming connections, skip all of the above, leave
`GLUETUN_INCOMING_PORT=no`, and everything else still works fine.

#### Check that it actually worked

- `docker logs gluetun` should end up saying it connected and print a public IP.
  That IP must not be your home IP.
- Open the app's WebUI. It is reachable on the gluetun container's IP and the
  port you published on gluetun, not on the app container.
- In qBittorrent, the incoming port should show as open once the forwarded port
  is wired up. If it is not, check the control server username and password
  match on both containers.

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
- **gluetun template** - [support thread](https://forums.unraid.net/topic/201502-support-binhex-gluetun-template).
  That thread is for the template itself, not for gluetun or your VPN provider.
