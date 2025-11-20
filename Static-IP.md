## Static IP configuration on Ubuntu 24.04 (Netplan + NetworkManager)

This procedure configures a static IPv4 address on interface `eno1`.

### 1. Check your network interface

```
ip a
```

### 2. Edit the Netplan configuration

File:

```
/etc/netplan/01-network-manager-all.yaml
```

Edit:

```
sudo nano /etc/netplan/01-network-manager-all.yaml
```

Insert:

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    eno1:
      dhcp4: false
      addresses:
        - 192.168.0.50/24
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
```

### 3. Fix permissions

```
sudo chmod 600 /etc/netplan/01-network-manager-all.yaml
```

### 4. Apply the Netplan configuration

```
sudo netplan apply
```

### 5. Disable DHCP in NetworkManager

Check the connection name:

```
nmcli connection show
```

Usually it is `netplan-eno1`.

Set the static IP in NetworkManager (required to prevent extra DHCP address):

```
sudo nmcli connection modify "netplan-eno1" ipv4.method manual ipv4.addresses "192.168.0.50/24" ipv4.gateway "192.168.0.1" ipv4.dns "1.1.1.1 8.8.8.8" ipv4.ignore-auto-dns yes ipv4.dhcp-hostname ""
```

Restart the connection:

```
sudo nmcli connection down "netplan-eno1"
sudo nmcli connection up "netplan-eno1"
```

### 6. Verify

```
ip a
```

Expected output:

```
inet 192.168.0.50/24
```
