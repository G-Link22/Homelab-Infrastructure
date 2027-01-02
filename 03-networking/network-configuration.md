# Network Configuration

## WireGuard (VM 102)

The only non-default network config in the lab. Everything else is just "bridge to vmbr0, get an IP."

```ini
# /etc/wireguard/wg0.conf

[Interface]
Address = 10.10.10.1/24
ListenPort = 51820
PrivateKey = <redacted>

PostUp = iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o ens18 -j MASQUERADE; iptables -A FORWARD -i wg0 -j ACCEPT
PostDown = iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o ens18 -j MASQUERADE; iptables -D FORWARD -i wg0 -j ACCEPT

[Peer]
PublicKey = <redacted>
AllowedIPs = 10.10.10.2/32
```

### What the PostUp/PostDown lines do

These run automatically when the tunnel starts and stops:

- **MASQUERADE** — rewrites outbound traffic from the tunnel subnet so it appears to come from the VM's own LAN IP. This is what lets the remote device reach other hosts on `192.168.1.0/24`, not just VM 102 itself.
- **FORWARD** — allows the VM's firewall to pass traffic between `wg0` and the LAN interface (`ens18`).

Without both rules, the tunnel would be a dead-end: the remote device could talk to VM 102 but nothing else on the network.

### Why `ens18`

That's the virtual NIC name inside VM 102 (as opposed to `nic0` on the Proxmox host). It's the interface that connects the VM to `vmbr0` and therefore to the LAN.   
