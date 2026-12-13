# Custom certificates with EasyRSA

[Back to the setup guide](README.md)

Use this path only if your firmware accepts custom server keys and client certificates and you want to manage a dedicated certificate authority (CA). A normal ASUS client export may already include everything needed. **Never initialize a new CA to fix a routing or DNS warning.**

Before replacing anything, verify local recovery access, back up the working configuration securely and plan how every device will switch. Some firmware can only restore its own certificate archive. If there is no compatible key editor, use the router-managed workflow.

## Create a new CA once

Use a trusted Mac with encrypted storage, outside any repository or synced folder. This small deployment example generates the device key on the same Mac. For separate machines, consider [EasyRSA’s separate request and signing workflows](https://easy-rsa.readthedocs.io/en/latest/) so private keys stay on their devices.

Install [EasyRSA](https://formulae.brew.sh/formula/easy-rsa) with Homebrew. The formula has its own default PKI directory. Set the path explicitly in the shell you will use.

```sh
brew install easy-rsa
umask 077
export EASYRSA_PKI="$HOME/asus-openvpn-ca/pki"
echo "$EASYRSA_PKI"
```

For a **new installation only**, run the following block after checking the path. It stops if the path differs from the one above or the parent directory already exists. Do not rerun `init-pki` in an existing PKI. Choose a strong CA passphrase, keep it in a password manager and give the CA a descriptive name.

```sh
test "${EASYRSA_PKI:-}" = "$HOME/asus-openvpn-ca/pki" &&
  mkdir -m 700 "$HOME/asus-openvpn-ca" &&
  easyrsa init-pki &&
  easyrsa build-ca
```

For later sessions, restore the same `umask` and `EASYRSA_PKI` using the first block. Confirm that `"$EASYRSA_PKI/ca.crt"` is your intended CA before issuing certificates. Back up the **entire** PKI securely, including its database and CA private key. Never upload `private/ca.key` to the router or a client.

## Issue server and device certificates

Run each command separately and stop on error. Accept the example common names or choose unique names matching your intended identities. Check the request name and role before confirming each signature. A router that starts unattended generally needs an unencrypted server key. Restrict access to it. Keep the client key passphrase-protected.

```sh
easyrsa gen-req server nopass
easyrsa sign-req server server
easyrsa gen-req macbook
easyrsa sign-req client macbook
```

Repeat **only the last two commands** with a new name for each extra device. Use the same CA, and keep a record of the device, certificate serial and expiry. Check the certificate chains and intended roles before uploading.

```sh
openssl verify -CAfile "$EASYRSA_PKI/ca.crt" -purpose sslserver "$EASYRSA_PKI/issued/server.crt"
openssl verify -CAfile "$EASYRSA_PKI/ca.crt" -purpose sslclient "$EASYRSA_PKI/issued/macbook.crt"
```

Both should report `OK`. If the router requires a DH parameters file, run `easyrsa gen-dh` and use `$EASYRSA_PKI/dh.pem`. Skip this for configurations that do not require a DH file.

## Install the right files

In **VPN Server → OpenVPN → Advanced → Keys and Certificates** (labels vary), match the fields below. All paths are relative to `$EASYRSA_PKI`. If an editor expects PEM, copy the complete matching `BEGIN` through `END` block, omitting any human-readable certificate dump.

| Destination | File | Purpose |
| --- | --- | --- |
| Router CA certificate and client `<ca>` | `ca.crt` | Public trust anchor |
| Router server certificate | `issued/server.crt` | Server identity |
| Router server key | `private/server.key` | Server only |
| Mac `<cert>` | `issued/macbook.crt` | This Mac’s certificate |
| Mac `<key>` | `private/macbook.key` | This Mac’s private key |

If exposed, enable TLS and client certificate verification. For additional username/password authentication, use a dedicated VPN account and keep password-only mode disabled.

### Optional control-channel key

Keep any working control-channel mode and key paired with its clients. For a new deployment, prefer `tls-crypt` when supported by both ends. Use the router’s generated key if available. If you must supply one, install the separate OpenVPN CLI and run **one** command for the chosen mode in a new setup. Never overwrite a live shared key.

```sh
brew install openvpn
```

For `tls-crypt`, omit the direction setting.

```sh
keyfile="${EASYRSA_PKI:?Set EASYRSA_PKI first}/private/tls-crypt.key"
test ! -e "$keyfile" && "$(brew --prefix openvpn)/sbin/openvpn" --genkey tls-crypt "$keyfile"
```

For `tls-auth`, use this command instead.

```sh
keyfile="${EASYRSA_PKI:?Set EASYRSA_PKI first}/private/ta.key"
test ! -e "$keyfile" && "$(brew --prefix openvpn)/sbin/openvpn" --genkey tls-auth "$keyfile"
```

Install the chosen key in the router’s matching control-channel field. It is distinct from the server identity key. With directional `tls-auth`, the client uses the complementary direction, typically `key-direction 1` for server direction `0`. For bidirectional mode omit the direction on both ends. See the [OpenVPN manual](https://openvpn.net/community-docs/community-articles/openvpn-2-7-manual/).

## Prepare and test the Mac profile

1. Apply the router settings, then export the **client** `.ovpn` and edit a private copy locally. Confirm the endpoint, port and protocol. Preserve `auth-user-pass` if credentials are required and check for `remote-cert-tls server`. A dedicated CA and server role check prevent a client certificate from serving as the server identity.
2. Check the three inline blocks against the table. Replace existing values even if populated with a generic client identity. Add missing blocks if required, removing corresponding external file directives. Use one block of each type, with closing tags `</ca>`, `</cert>` and `</key>`. Never include the CA private key or the router’s server key.
3. If enabled, check that the matching `<tls-crypt>` or `<tls-auth>` block contains the shared key, with the direction set as above. Preserve its PEM-style delimiters. Protect the file and transfer it only to its intended device.
4. [Import and test](README.md#configure-tunnelblick) under a new profile name. Verify both the server identity and access from outside the LAN before retiring the working profile.

For a lost device, disable its VPN account if applicable. With EasyRSA, revoke the affected certificate (for this example, `easyrsa revoke macbook`) and generate an updated list with `easyrsa gen-crl`. The router must load and enforce `$EASYRSA_PKI/crl.pem` for revocation to take effect. Verify that the old credential is refused and renew the list before its expiry to prevent lockouts. If the firmware cannot enforce revocation, plan a credential or trust rotation with local recovery access. Replace exposed shared keys across affected clients as well.
