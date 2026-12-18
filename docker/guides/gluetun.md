# Gluetun Guide

## What you need before you start

1. A VPN provider account that supports port forwarding if you want incoming
   connections (useful for torrents). PIA, ProtonVPN and AirVPN all do.
2. Your provider credentials:

- **ProtonVPN (WireGuard, what I use):** a WireGuard private key. Generate a
  WireGuard config in your ProtonVPN account and copy the `PrivateKey` line.
- **PIA (OpenVPN):** your PIA username (looks like `p1234567`) and password.
- **AirVPN (WireGuard):** a WireGuard private key from your AirVPN client area.

1. Your LAN subnet in CIDR form, for example `192.168.1.0/24`, covered in the
   next section if you are not sure how to work that out.
2. The non VPN version of your app image. These are drop in replacements:

- `arch-delugevpn` becomes [arch-deluge](https://github.com/binhex/arch-deluge)
- `arch-qbittorrentvpn` becomes [arch-qbittorrent](https://github.com/binhex/arch-qbittorrent)
- `arch-sabnzbdvpn` becomes [arch-sabnzbd](https://github.com/binhex/arch-sabnzbd)

Gluetun's full provider list and the exact variable names for each one are in
its wiki: <https://github.com/qdm12/gluetun-wiki>

## UNRAID users

1. Install **my** Gluetun template, `binhex-official-gluetun`, from Community
   Applications (search for `gluetun` and pick the one by binhex). Suggestion is
   to name the container after the app/protocol/purpose it will serve, for
   example `gluetun-qbittorrent`.

   Please use my template rather than one built by somebody else. Mine carries
   the current environment variables, including `VPN_PORT_FORWARDING`,
   `HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE` and the rest of the control server
   settings that the automatic incoming port setup depends on. A third party
   Gluetun template may be missing those, and then the port forwarding side will
   simply not work.

2. Fill in the Gluetun template. This is the bare minimum that matters:

   | Variable | Value | Notes |
   | --- | --- | --- |
   | `VPN_SERVICE_PROVIDER` | `<your vpn provider>` | ProtonVPN recommended. |
   | `VPN_TYPE` | `wireguard` or `openvpn` | Gluetun only currently supports `openvpn` out of the box for VPN provider PIA |
   | `WIREGUARD_PRIVATE_KEY` | `<your wireGuard private key>` | ProtonVPN and AirVPN only. |
   | `OPENVPN_USER` | `<your vpn username>` | Fill in if using `VPN_TYPE` `openvpn`, else skip, contact your VPN provider for this. |
   | `OPENVPN_PASSWORD` | `<your vpn password>` | Fill in if using `VPN_TYPE` `openvpn`, else skip, contact your VPN provider for this. |
   | `SERVER_COUNTRIES` | `<selected country>` | Country you want to exit from. Leave the city, region and hostname fields blank unless you need them. |
   | `FIREWALL_OUTBOUND_SUBNETS` | `<your lan range in CIDR format>` | Your LAN subnet in CIDR form e.g. `192.168.1.0/24`, [see here](https://github.com/binhex/documentation/blob/master/docker/guides/gluetun.md#faq-1-identify-lan) if you are unsure what this should be. |
   | `VPN_PORT_FORWARDING` | `on` | Skip it if you do not want incoming connections. |
   | `PORT_FORWARD_ONLY` | `on` | Only connect to endpoints that support port forwarding; set to `on` if `VPN_PORT_FORWARDING` is `on`. Skip it if you do not. |
   | `HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE` | `{"auth":"basic","username":"<your control server username>","password":"<your control server password>"}` | Only if you want the app to pick up the forwarded port automatically (see the next section). |

   Other fields that are not environment variables:

   - `Path: /gluetun` set it to somewhere on your cache, for example
     `/mnt/cache/appdata/config/gluetun-qbittorrent`.
   - Leave `Extra Parameters` as the template gives it. It already contains
     `--cap-add=NET_ADMIN --device /dev/net/tun:/dev/net/tun`, which Gluetun
     needs to create the tunnel.
   - If you set the control server auth role, keep the control server
     **container** port at `8000`. The host side of that mapping can be
     anything that is free, for example `8001`, because the app talks to
     Gluetun internally and always uses `8000`.
3. Add the app's WebUI port to the **gluetun** template, not to the app. For
   example a port mapping of `8080` to `8080` for qBittorrent's WebUI, or `8112`
   to `8112` for Deluge. Once the app sits inside Gluetun's network, Gluetun
   owns all the published ports.
4. Now edit the app container, for example `binhex-qbittorrent`:

   | Variable | Value | Notes |
   | --- | --- | --- |
   | `Network Type` | `<gluetun container name>` | Enter the Gluetun container name, for example `gluetun-qbittorrent`. |
   | `GLUETUN_INCOMING_PORT` | `yes` | Only if you enabled port forwarding. |
   | `GLUETUN_CONTROL_SERVER_PORT` | `8000` | Port of the Gluetun HTTP Control Server. |
   | `GLUETUN_CONTROL_SERVER_USERNAME` | `<your control server username>` | Same username as in the Gluetun auth role. |
   | `GLUETUN_CONTROL_SERVER_PASSWORD` | `<your control server password>` | Same password as in the Gluetun auth role. |

   - **Remove the app's own port mappings.** They are no longer used, because
     the ports are now defined in the Gluetun container.

5. Start the Gluetun container first, watch its log until it reports it is
connected and shows your VPN public IP, then start the app.

### Notes

- It is recommended **NOT** to backup the Gluetun container via the UNRAID Plugin `Appdata Backup` - The reason for this is that 'Appdata Backup' can cause the Gluetun container to be stopped in order to be backed up, this would cuase an interruption in the networking and thus cause failures for all containers sharing the Gluetun containers network.
- It is recommended **NOT** to automatically update the Gluetun container vias the UNRAID Plugin `CA Auto Update Applications` - The reason for this is that a Docker image update requires the deletion and re-creation of the Gluetun container, this will cause an interruption for all containers sharing the Gluetun containers networking. If you wish to update Gluetun then please stop all containers sharing the Gluetun container network, update the Gluetun container and then start the containers sharing the Gluetun containers network again through the UNRAID Web UI Docker page (NOT the Dashboard or CLI).

## Non-UNRAID users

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
    -e HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE='{"auth":"basic","username":"<username>","password":"<password>"}' \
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
    -e GLUETUN_CONTROL_SERVER_USERNAME=<username> \
    -e GLUETUN_CONTROL_SERVER_PASSWORD=<password> \
    -e WEBUI_PORT=8080 \
    -e PUID=0 \
    -e PGID=0 \
    binhex/arch-qbittorrent
```

Two things that catch people out here:

- **The app must not publish ports itself.** `--network=container:gluetun` means
  the app shares Gluetun's network, so the port mapping belongs on Gluetun. That
  is why the example above has `-p 8080:8080` on Gluetun and none on the app.
- **The control server port is the container port**, `8000`, not whatever port
  you might have published on the host. The app is inside Gluetun's network, so
  it talks to Gluetun's control server locally.

## FAQ 1. Identify LAN

Q. How do i identify what my LAN subnet is in CIDR (/XX) format?

This is the bit most people trip over. Gluetun blocks access to private networks
by default, which is a good thing, but it means it cannot reach back into your
own network until you tell it which network that is. That is what
`FIREWALL_OUTBOUND_SUBNETS` is for, and it wants a **subnet in CIDR notation**,
which is not the same thing as your IP address.

You need two numbers from any machine on your LAN: its IP address and its subnet
mask. Then you combine them into one network value.

**Windows**, run `ipconfig` and read these two lines:

```text
IPv4 Address. . . . . . . . . . . : 192.168.1.10
Subnet Mask . . . . . . . . . . . : 255.255.255.0
```

**Linux, UNRAID or macOS**, run `ifconfig` and look for `inet` and `netmask`:

```text
inet 192.168.1.10  netmask 255.255.255.0
```

macOS shows the netmask in hex, for example `netmask 0xffffff00`, which is the
same thing as `255.255.255.0`.

In both cases the IP is `192.168.1.10` and the subnet mask is `255.255.255.0`,
which is a `/24`. Take the first three numbers of the IP and put `/24` on the
end, and you have `192.168.1.0/24`, which is the value you want:

```bash
FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24
```

Nearly every home network is one of these two:

| Subnet mask     | Prefix | What you enter                                                      |
| --------------- | ------ | ------------------------------------------------------------------- |
| `255.255.255.0` | `/24`  | first three numbers of your IP, then `.0/24`, e.g. `192.168.1.0/24` |
| `255.255.0.0`   | `/16`  | first two numbers of your IP, then `.0.0/16`, e.g. `192.168.0.0/16` |

If your mask is something else, put your IP address and subnet mask into an
online CIDR calculator such as <http://www.subnet-calculator.com/cidr.php> and
copy the network value it gives you. Some tools show the prefix already, for
example `inet 192.168.1.10/24`, in which case the value you want is the same
first three numbers with `.0/24` on the end.

If you have more than one LAN, separate the values with a comma:

```bash
FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24,192.168.2.0/24
```

## FAQ 2. ProtonVPN connection issues

Q. ProtonVPN is unstable when i have multiple Gluetun containers running, why
and how can i fix this?

If you run more than one Gluetun container on ProtonVPN over WireGuard, **each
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
   `WIREGUARD_PRIVATE_KEY` on that Gluetun container.
5. Repeat for as many tunnels as you need, one key and one server per tunnel,
   and keep a note of which key belongs to which container.

## FAQ 3. PIA connection issues

Q. I cannot seem to connect to PIA and i keep seeing the following message, what
is the issue and how do i fix it?

`WARN [openvpn] TLS Error: TLS key negotiation failed to occur within 20 seconds (check your network connectivity)`

At present **(as of 1st Dec 2026)** PIA is going through a transition on it's
VPN servers which is causing a ripple effect with Gluetun connectivity. The fix
is to force update the list of servers from PIA, this can be achieved by doing
the following procedure:

1. Stop the Gluetun container.
1. Left click the container and select edit.
1. If your template has this env var then delete it:
   `PRIVATE_INTERNET_ACCESS_OPENVPN_ENCRYPTION_PRESET`
1. Copy the host path for path Container Path: /gluetun
1. Run the following from an UNRAID 'terminal' (not the containers console),
   replacing the angled brackets with the host path from step 3. - this forces an
   update of the list of servers from PIA to ensure you have the latest server
   list:

```bash
docker run --rm -v <host path to root of gluetun config>:/gluetun qmcgaw/gluetun update -providers "private internet access" -minratio 0.1

```

1. Wait for this to complete it can take a minute or two.
1. Start Gluetun container.

## FAQ 4. Assigning incoming port to application

Q. I need an incoming port for my application, how do i get the Gluetun assigned
incoming port set for my application automatically?

Gluetun has support for many popular VPN prpoviders, including providers which
assign dynamic ports, such as ProtonVPN and PIA. In order to get the incoming
port assigned set for your application please perform the following:

- Set 'Network type' to 'Container'.
- Set 'Container network' to `<name of the container running gluetun>`.
- Make a note (screenshot works well) of all ports assigned for the application
  (you will need to create these in the Gluetun container configuration).
- Remove all ports for the application container.
- Set 'GLUETUN_INCOMING_PORT:' to 'yes'.
- **Optional** Change 'GLUETUN_CONTROL_SERVER_PORT' to the value in the Gluetun
  container.
- **Optional** Change 'GLUETUN_CONTROL_SERVER_USERNAME' to the value in the
  Gluetun container.
- **Optional** Change 'GLUETUN_CONTROL_SERVER_PASSWORD' to the value in the
  Gluetun container.
- Go to the Gluetun container and add in the application ports.

**Notes:**

- Not all docker images support automatic assignment of the incoming port, the
  binhex containers have built in support for Gluetun port assignment, this may
  not be true for docker images from other developers.
- Most applications do NOT require an incoming port, please only use this if the
  application requires it as it adds complexity.

## FAQ 5. View VPN assigned incoming port

Q. I want to find out what the gluetun incoming port is, how do i do this?

- To view the assigned incoming port you can look at the contents of the text
  file `forwarded_port` located in the root of the host path for the bind mount of
  `/gluetun`, if you have a successful port assignment then you should see
  the value of the port shown.

## FAQ 6. Verify VPN tunnel IP

Q. I want to verify that the VPN tunnel is working in my applications container,
how do i do this?

- Run the following command from your terminal (host machine, not container):

```bash
docker logs gluetun
```

This should end up saying it connected and print a public IP, that IP must not
be your ISP assigned IP.

## FAQ 7. Verify application container public IP

Q. I want to verify that the application container using the gluetun containers
network has a VPN assigned public IP address, how do i do this?

- UNRAID Users - Left click the application container and select 'console' then
  run `curl ifconfig.io` if the returned IP address is not your ISP assigned IP
  then you correctly connected to the VPN tunnel.

- Non UNRAID Users - Run `docker exec -it <container name> bash` and then run
  `curl ifconfig.io` if the returned IP address is not your ISP assigned IP then
  you correctly connected to the VPN tunnel.

## FAQ 8. Verify port forward

Q. I want to verify that the VPN incoming port assigned is correctly configured
for the application (Deluge/qBittorrent/Nicotine) how do i do this?

So each application will have its own place to identify the incoming port, i
shall cover 3 popular applications:

- Deluge

1. Open the Deluge Web UI
1. Click on 'Preferences'
1. Click on 'Network'
1. Incoming port will be the value for 'Incoming Port'
1. Identify if the port matches the port [assigned to the Gluetun container](https://github.com/binhex/documentation/blob/master/docker/guides/gluetun.md#faq-5-view-vpn-assigned-incoming-port)

- qBittorrent

1. Open the qBittorrent Web UI
1. Click on 'Options'
1. Click on 'Connection' tab
1. Incoming port will be the value for 'Port used for incoming connections:'
1. Identify if the port matches the port [assigned to the Gluetun container](https://github.com/binhex/documentation/blob/master/docker/guides/gluetun.md#faq-5-view-vpn-assigned-incoming-port)

- Nicotine+

1. Open the NoVNC Web UI
1. Click on 'Configure chats' (also know as 'Preferences')
1. Go to 'Network' on the left
1. Look for the port number (number after the colon) for 'Public IP address'
1. Identify if the port matches the port [assigned to the Gluetun container](https://github.com/binhex/documentation/blob/master/docker/guides/gluetun.md#faq-5-view-vpn-assigned-incoming-port)

## FAQ 9. Warnings shown in Gluetun

Q. I am seeing the following warnings in the Gluetun log, what is causing this and how can i fix it?

```text
2026-12-02T22:56:06Z WARN BLOCK_SURVEILLANCE is obsolete because its DNS block lists are not longer maintained
2026-12-02T22:56:06Z WARN DNS_KEEP_NAMESERVER is obsolete because you should use the built-in server which now forwards local names to private DNS resolvers found in /etc/resolv.conf at container start
2026-12-02T22:56:06Z WARN You are using the old environment variable STORAGE_FILEPATH, please consider changing it to STORAGE_SERVERS_DIRECTORY_PATH
2026-12-02T22:56:06Z WARN You are using the old environment variable FIREWALL_DEBUG, please consider changing it to FIREWALL_IPTABLES_LOG_LEVEL
2026-12-02T22:56:06Z WARN You are using the old environment variable DNS_ADDRESS, please consider changing it to DNS_UPSTREAM_PLAIN_ADDRESSES
```

Thisi s due to changes in the Gluetun image which require changes to the
template, this has been done however updates are not pushed out to end users so
you will need to fix up your configuration manually, here are the changes:

1. Delete variable (env var) `BLOCK_SURVEILLANCE`
1. Delete variable (env var) `DNS_KEEP_NAMESERVER`
1. Delete variable (env var) `DNS_UPSTREAM_PLAIN_ADDRESSES` (can cause ip leak, thus recommend delete)
1. Rename variable (env var) `STORAGE_FILEPATH` to `STORAGE_SERVERS_DIRECTORY_PATH` and change the value to be `/gluetun/storage/`
1. Rename variable (env var) `FIREWALL_DEBUG` to `FIREWALL_IPTABLES_LOG_LEVEL` and set the value to `info`

## FAQ 10. Multiple Gluetun containers

Q. I have multiple applications that i would like to run through the Gluetun
VPN tunnel, do i need multiple Gluetun containers or can i get multiple
applications to share the networking of a single Gluetun containers network?

You will need a seperate Gluetun container for every application that requires
an incoming port.

If you have several containers that do not require an incoming port then they
can share a single Gluetun containers network (as long as no port conflicts
exist).

For example:-

- gluetun-bittorrent
  - Application container(s):- qBittorrent
  - Notes:- Requires incoming port

- gluetun-soulseek
  - Application container(s):- Nicotine+
  - Notes:- Requires incoming port

- gluetun-generic
  - Application container(s):- Byparr, Bitmagnet, Jackett, Prowlarr
  - Notes:- No incoming port required, shared tunnel

If you want to setup multiple Gluetun containers then ensure that the host port
is unqiue (increment port by 1 for example) and the configuration paths are
unique (use container name for the config path) for each container.

Note: If you are using VPN provider ProtonVPN then please ensure you read [this](https://github.com/binhex/documentation/blob/master/docker/guides/gluetun.md#faq-2-protonvpn-connection-issues)

## FAQ 11. Gluetun startup issues

Q. I am seeing the error `starting port forwarding service: port forwarding for
the first time: server does not support port forwarding - retrying in 5s
(attempt 1/30)` what does this mean and how can i fix it?

This is due to the VPN endpoint that Gluetun connected to not supporting port
forwarding, but you have `VPN_PORT_FORWARDING` set to `on`. The fix is to ensure
that `PORT_FORWARD_ONLY` is set to `on`, thus ensuring any endpoint you connect
to always supports port forwarding - see [Step 2.](https://github.com/binhex/documentation/blob/master/docker/guides/gluetun.md#unraid-users)

Q. I am seeing the error `getting external IPv4 address: <err> - make sure you
have +pmp at the end of your OpenVPN username or that your Wireguard key is set
to work with PMP` what does this mean and how can i fix it?

This is specific to ProtonVPN and the use of OpenVPN, if you use this
combination then you must ensure that you suffix the ProtonVPN username with
`+pmp`.

## FAQ 12. UNRAID template issues

Q. I am seeing an error when attempting to 'apply' (start) the binhex Gluetun
container, why is this happening and how can i fix it?.

There is currently a UNRAID limitation on UNRAID Template sizes, due to fact
that the Gluetun container has a lot of env vars this limit can be exceeded
leading to a incorrectly trimmed template. Issiue the following command to
temporarily extend the permitted maximum env vars:

```bash
echo "max_input_vars = 2000" > /etc/php.d/zz-max-input-vars.ini
/etc/rc.d/rc.php-fpm reload
```

**Note** If you want to make this change permanent then please add the above to
your UNRAID 'go' file (boot startup script).
