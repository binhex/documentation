# qBittorrent FAQ

## FAQ 1. Slow download speeds

Q. My download/upload speeds are low when connected to the VPN tunnel. What could be the cause of this?

There are multiple potential causes for low speeds. Here is a list of the qBittorrent specific ones:

- Use TCP - There have been reports of significant speed increases by setting 'Peer connection protocol' to 'TCP'. This can be achieved by going to 'Options' in the qBittorrent Web UI, then select 'Connection' tab and then set 'Peer connection protocol' to 'TCP' and click on 'save at the bottom'.

- For general tips on improving speed for the Bittorrent protocol see [Bittorrent FAQ's](https://github.com/binhex/documentation/blob/master/docker/faq/bittorrent.md#faq-1-slow-download-speeds)

## FAQ 2. Changing Web UI port

Q. I need to run the qBittorrent Web UI on a different port as port 8080 is conflicting with an existing container/service. I have changed the host side of the port, but this does not seem to have worked and I cannot now access the qBittorrent Web UI. Why is this, and how can I fix it?

qBittorrent has built-in security measures (CSRF protection) to ensure that the port you are requesting from (host port) and the port qBittorrent is listening on (container port) are the same. However, due to this running in a Docker container, this may not always be the case, especially when you want to change the port as it conflicts with an existing application. This leads to how to fix this issue:

1. Open Unraid Web UI/Docker, left-click qBittorrent, and select `Edit`.
2. Go to `Container Variable: WEBUI_PORT`, click on `Edit`, and set the `Value` to the port number you want to run the Web UI on, then click `Save`.
3. Find `Port: Web Interface:` and click on `Remove`.
4. Click on the blue link `Add another Path, Port, Variable, Label or Device` and select `Config Type` of `Port`.
5. Set the `Container Port:` and `Host Port:` to the **SAME VALUE** as the `Container Variable: WEBUI_PORT`, then click on `Add`.
6. Click on `Apply` at the bottom and wait for the container to be recreated.
7. Attempt access to the qBittorrent Web UI using the new port.
