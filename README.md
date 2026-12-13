# ASUS OpenVPN on macOS with Tunnelblick

Connect a Mac to the OpenVPN **server** on your home ASUS router. Decide first whether you want to reach home devices or also use your home internet connection. Both configurations can show **Connected**.

| Goal | ASUS “Client will use VPN to access” | Older Merlin label | Public IPv4 away from home |
| --- | --- | --- | --- |
| Browse through home and reach home devices (full IPv4 tunnel) | **Internet and local network** | **Both** | Home network’s internet exit |
| Reach home devices and browse through local Wi-Fi (split tunnel) | **Local network only** | **LAN only** | Usually unchanged |

The router supplies routes in both examples. Leave **Route all IPv4 traffic through the VPN** unchecked in Tunnelblick when using these settings. [Verify the result](#verify-the-connection) after connecting.

> **Already connected but seeing the old IP and DNS warnings?** If you want a full tunnel, check the router mode above and the log’s `PUSH_REPLY`. The earlier guide selected LAN only and added public DNS servers outside the LAN route. [Update routing and DNS](#updating-an-existing-setup) without replacing certificates.

## Before you start

- Use a supported router with current security updates and OpenVPN **server** support. The router examples below use the RT-AC68U interface from Asuswrt-Merlin 386.1. ASUS lists the [RT-AC68U as end of life](https://www.asus.com/event/network/EOL-product/). Use the images to locate controls only. For a new internet-facing deployment, choose supported hardware and firmware.
- Check internet reachability. The simplest setup has a public WAN IPv4 address. With another router in front, forward only the configured VPN protocol and port to the ASUS WAN address on that upstream router. With ISP carrier-grade NAT, ask about a public address. Dynamic DNS (DDNS) tracks a changing address but cannot open an inbound path through carrier-grade NAT.
- Keep the VPN subnet, home LAN and remote LAN distinct. Example networks are `10.8.0.0/24` for the VPN and `192.168.1.0/24` for home. A hotel using the same subnet as home can make a home device unreachable. Try a phone hotspot before renumbering anything.
- When traveling, keep a working profile and an independent recovery path. Applying router settings can interrupt everyone on the server. If the VPN is your only way in, defer changes that could lock you out. Use private LAN addresses through the VPN for administration and remote desktop. Avoid opening management ports to the internet. Test an alternative before removing any existing recovery path.

## Configure the router

1. From a trusted LAN connection, open the router’s administration page. Go to **VPN → VPN Server → OpenVPN**. Enable the server for a new setup. See [ASUS instructions by firmware version](https://www.asus.com/us/support/faq/1008713/).
2. Under **General**, select the access mode in the table. **Internet only** on some Merlin builds excludes home LAN access. Create a dedicated VPN user with a unique password separate from the router administrator.
3. Under **Advanced**, where available, use **TUN**, **UDP** (commonly port **1194**) and **TLS**. Keep compression disabled. Prefer negotiated AEAD ciphers such as AES-GCM or ChaCha20-Poly1305 supported by both peers. Use `tls-crypt` for control-channel protection on a new setup if both ends support it. For certificate plus password authentication, enable username/password authentication and leave **Username / Password Auth. Only** off. Confirm your firmware can issue or accept the required client credentials.
4. For home DNS, enable **Advertise DNS to clients** if available. Check that the advertised resolver accepts requests from the VPN. In split mode, a home resolver may receive queries for public names too. Omit extra public DNS pushes unless you intend to use them and have checked their routes.
5. A new setup using the built-in access modes needs no custom routing block. Apply the settings, wait for initialization and choose **Export OpenVPN configuration file**. Keep the separate router certificate backup private.
6. Inspect the exported `.ovpn` locally. Its `remote` line should name your reachable WAN address or DDNS hostname and the correct port. Check the protocol and server certificate verification (typically `remote-cert-tls server`). Preserve the exported CA and matching control-channel settings. If verification fails, fix the profile or certificates before connecting.

Use the router’s standard export when it supplies the credentials required by the selected mode. For your own CA or separate device certificates, follow [Custom certificates with EasyRSA](EASYRSA.md) before importing. Generating a new CA invalidates trust in the old setup if you install it in place of the old CA.

<details>
<summary>Merlin 386.1 screenshots · Full IPv4 tunnel and LAN access</summary>

**General** — This edited example shows **Both**. For a split tunnel, choose **LAN only** instead. Merlin displays the administrator account automatically. Use the **+** button to add a dedicated VPN user.

![Merlin General with Both selected for home internet and LAN access](screenshots/ASUS%20Router%20General%20Settings.png)

**Advanced** — In this edited example, **Advertise DNS to clients** is on and **Custom Configuration** is empty. Merlin calls `tls-crypt` **Encrypt channel**. Changing this setting requires matching client profiles. Keep a working pair while traveling. See the [386.1 interface](https://github.com/Asuswrt-Merlin/asuswrt-merlin.ng/blob/386.1/release/src/router/www/Advanced_VPN_OpenVPN.asp) and [server configuration](https://github.com/Asuswrt-Merlin/asuswrt-merlin.ng/blob/386.1/release/src/router/libovpn/openvpn_setup.c).

![Merlin Advanced with Encrypt channel selected, DNS advertised, compression disabled and custom settings empty](screenshots/ASUS%20Router%20Advanced%20Settings.png)

</details>

## Configure Tunnelblick

1. Install [Tunnelblick](https://tunnelblick.net/) and open your trusted `.ovpn` file. Choose **Only Me** for a personal Mac. A profile can contain a private key and shared secrets. Keep it out of email, public repositories and shared folders.
2. Open **VPN Details → Configurations**, select the profile, then **Settings**.
3. Choose **Set DNS/WINS → Set nameserver** to apply VPN DNS and enable **Monitor network settings**. Leave the OpenVPN version at its supported default.
4. Leave **Route all IPv4 traffic through the VPN** off for both router-managed modes. For this IPv4 setup, enable **Disable IPv6 unless the VPN server is accessed using IPv6**. This guide assumes the connection to the server uses IPv4.
5. Connect from outside the home LAN and enter the VPN credentials if prompted. Check **Log** for `Initialization Sequence Completed` and the routes and DNS servers in `PUSH_REPLY`.

**If the tunnel drops**, “Do nothing” can let traffic resume over local Wi-Fi. If you need traffic to stop instead, review the unexpected-disconnect action and test recovery locally before relying on it while traveling. The public IP check only reports a change. In split mode you can disable that check for the profile once you have verified LAN access.

<details>
<summary>Tunnelblick screenshot · Router-managed routing</summary>

This edited example uses Tunnelblick 10.0.3. The router supplies the routes, so the IPv4 override is off. The optional public IP check is shown off after repeated successful checks. You can enable it during initial testing.

![Tunnelblick with Set nameserver, monitoring and IPv6 suppression enabled, and the IPv4 override and public IP check unchecked](screenshots/Tunnelblick%20Settings.png)

</details>

## Updating an existing setup

1. Save the working settings first. Prefer the router’s access selector. Check for `redirect-gateway` in the server’s `PUSH_REPLY`, the client profile and any custom server configuration. Tunnelblick’s [IPv4 checkbox](https://tunnelblick.net/czUsing.html) adds `redirect-gateway def1` too. **Choose one source** for the redirect.
2. If the server already sends `redirect-gateway def1` and OpenVPN warns about duplicate redirects, disconnect, uncheck the Tunnelblick IPv4 override and reconnect. Check for duplicate profile or server directives if the warning persists. For example, `#push "redirect-gateway def1"` is a comment. Leave it disabled when the router already sends the redirect.
3. If the router sends only a LAN route and you need full IPv4 from one Mac, temporarily try the checkbox while disconnected, then reconnect. This only works if the server permits internet forwarding and has a return path (usually NAT). Revert the checkbox if browsing fails. For sustained use, configure the router mode when you have recovery access.
4. If you copied the old custom block, review `push "dhcp-option DNS 8.8.8.8"` and `push "dhcp-option DNS 8.8.4.4"`. In split mode they normally travel outside the tunnel. Remove unwanted pushes after confirming a working VPN resolver. In full mode they can travel through the tunnel. The choice of resolver and the route to it are separate. The old `persist-key` and `persist-tun` lines do not establish routes or configure DNS.
5. Reconnect to receive new server pushes. Re-export and import under a new name if client-side settings, credentials or embedded keys changed. Keep the original until verification succeeds.

## Verify the connection

Run this on the Mac **before and after** connecting from a different network. It sends a public IPv4 check to [ipify](https://www.ipify.org/). Compare with the home network’s known public IPv4, which can differ from the VPN endpoint on multi-WAN networks.

```sh
curl -q -4 --noproxy '*' -fsS --max-time 10 https://api.ipify.org
echo
```

While connected, replace the example home address with your router or another known LAN device. The loop checks the actual IPv4 resolvers macOS lists, including any scoped resolvers. It sends no DNS queries to them.

```sh
home_ip=192.168.1.1
netstat -rn -f inet | grep -E '^default|^0/1|^128\.0/1|utun'
scutil --dns | grep 'nameserver'
for ip in "$home_ip" 1.1.1.1 203.0.113.1 $(scutil --dns |
  awk '/nameserver\[[0-9]+\]/ && $3 ~ /^[0-9.]+$/ {print $3}' | sort -u)
do
  echo "Route to $ip"
  route -n get "$ip" | grep -E 'gateway:|interface:'
done
```

| Check | Full IPv4 | Split |
| --- | --- | --- |
| Home device | VPN interface and a known LAN service responds | Same |
| Public IPv4 and route lookups in both halves of IPv4 space | Home exit and VPN interface | Local exit and ordinary local interface |
| DNS servers intended to use the VPN | VPN interface | VPN interface for home DNS. Public resolvers may bypass it |

- Match the interface to the **current** OpenVPN log (for example, `utun4`). Other VPNs and macOS services can have their own `utun` interfaces. `203.0.113.1` is a documentation address used only for a local route lookup.
- With [OpenVPN’s `def1`](https://openvpn.net/community-docs/community-articles/openvpn-2-7-manual/), `0/1` and `128.0/1` take precedence over the Wi-Fi default. The original default and a direct route to the VPN endpoint are expected. More specific routes still win.
- Test a LAN service by **private IP**. To check a home DNS server directly, use `dig +time=3 +tries=1 @"$home_ip" example.com A` if that host provides DNS. Check for an answer. A direct query tests that server alone. Compare with `dscacheutil -q host -a name example.com` for macOS resolution. A browser DNS test shows upstream resolvers, which can include forwarders or browser secure DNS. It cannot identify the Mac’s route to a private resolver.
- These checks describe a connected session. They cannot rule out every app-specific proxy, DNS override or path during reconnection.

### Check IPv6 separately

For a Wi-Fi connection using the IPv4-only setup above, expect IPv6 off on that service. Substitute the active network service name if different.

```sh
networksetup -getinfo "Wi-Fi" | grep -i ipv6
netstat -rn -f inet6 | grep default
route -n get -inet6 2606:4700:4700::1111
curl -q -6 --noproxy '*' -fsS --max-time 8 https://api6.ipify.org
echo
```

An unreachable route and a failed IPv6 request are consistent with IPv6 being disabled. A name resolution error alone leaves connectivity untested, which is why the numeric route lookup is included. Interface-scoped `fe80::%utun…` entries alone do not show a leak. If a public IPv6 address appears, identify its network and the selected interface before relying on this setup. [ipify’s](https://www.ipify.org/) `api64` endpoint accepts both families, and [curl documents IPv4-mapped results on macOS](https://curl.se/docs/manpage.html#--ipv6).

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No server response | Check WAN reachability, DDNS, protocol, port and the router log. Test from a different network. Keep WAN administration disabled. |
| An old profile mentions `ncp-ciphers` or a missing `cipher` | If the log shows a negotiated data cipher and a successful connection, these notices do not explain a routing problem. Prefer a fresh export over enabling legacy BF-CBC. |
| Authentication or certificate error | Check the VPN account, device clock, CA, certificate purpose, validity, matching key and control-channel settings. Keep verification enabled. |
| Connected, but home devices fail | Check the LAN route, subnet overlap, access mode and the device firewall. A successful public IP check says nothing about the LAN service. |
| Connected, but browsing fails | Check routing and internet forwarding first. If IP connectivity works, inspect DNS and query the intended resolver. Flushing a cache cannot fix a missing route. |
| `dns up command exited with status 127` | Check the helper path in the preceding line and the subsequent Tunnelblick DNS script output. Confirm the effective resolvers and test resolution before concluding DNS failed. |
| IP checking disabled after five changes | Tunnelblick can retire the [optional public IP check](https://tunnelblick.net/cIpInfo.html) after repeated successes. The VPN stays enabled. Recheck manually after configuration changes. |

When asking for help, redact usernames, DDNS names, public IPs and identifiers. Never post a full profile, private key, shared TLS key or router backup.

## Other clients

- **iOS and Android** — Install OpenVPN Connect, transfer a device-specific profile privately (for example, via a trusted local transfer) and [import the file](https://openvpn.net/connect-docs/import-profile/). Test from cellular data. Tunnelblick preferences apply only to the Mac.
- **ASUS as an outbound client** — To send devices on your home network to a separate VPN provider, use that provider’s profile with [VPN Fusion](https://www.asus.com/global/support/faq/1051131/) or **VPN Client** on older firmware. This is independent of hosting a server for remote access.
