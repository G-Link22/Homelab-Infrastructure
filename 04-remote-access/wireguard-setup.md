# WireGuard Setup

This is the one-time build for the WireGuard tunnel I use to access the lab remotely. Everything below runs on VM 102 (Ubuntu Server 26.04) unless noted otherwise. Once it's configured, it just runs with no ongoing management needed.   

## Router

Port-forwarded UDP `51820` on the router to `192.168.1.113`. That's the only port exposed to the internet.

## Install (VM 102)

```bash
apt update
apt install wireguard-tools
```

## Generate Keys

```bash
wg genkey          # PrivateKey (stays on server)
wg pubkey          # derives PublicKey from the line above
```

Generated a second key pair on the laptop for the peer.

## Server Config

Created `/etc/wireguard/wg0.conf` with the interface address, listen port, private key, and the peer's public key. Added the `PostUp`/`PostDown` iptables rules for NAT and forwarding (explained in `03-networking/network-configuration.md`).

```bash
wg-quick up wg0
systemctl enable wg-quick@wg0
```

`enable` is what makes it come back on reboot without me touching it.

## Client (Laptop)

Created a matching config with the server's public key, the server's public IP and port as `Endpoint`, and `AllowedIPs = 10.10.10.0/24` (so all LAN traffic routes through the tunnel).

```bash
wg-quick up wg0
```

## Verify

```bash
wg show            # confirms the peer is connected
ping 10.10.10.1    # tunnel is up
ping 192.168.1.2   # NAT is working, can reach Proxmox
```

![WireGuard Connection Verification](../screenshots/wireguard/wg-verify.png)   

That's the whole build. Once it's up, I don't touch it unless I add a peer.   
