## Konfiguracja statycznego IP w Ubuntu 24.04 (Netplan + NetworkManager)

Poniższa procedura pozwala ustawić statyczny adres IPv4 na interfejsie `eno1`.

### 1. Sprawdź nazwę interfejsu

```
ip a
```

### 2. Edytuj konfigurację Netplan

Plik konfiguracyjny:

```
/etc/netplan/01-network-manager-all.yaml
```

Edytuj:

```
sudo nano /etc/netplan/01-network-manager-all.yaml
```

Wstaw:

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

### 3. Popraw uprawnienia pliku

```
sudo chmod 600 /etc/netplan/01-network-manager-all.yaml
```

### 4. Zastosuj Netplan

```
sudo netplan apply
```

### 5. Wyłącz DHCP w NetworkManager

Sprawdź nazwę połączenia:

```
nmcli connection show
```

Zwykle jest to `netplan-eno1`.

Ustaw statyczny adres również w NetworkManager:

```
sudo nmcli connection modify "netplan-eno1" ipv4.method manual ipv4.addresses "192.168.0.50/24" ipv4.gateway "192.168.0.1" ipv4.dns "1.1.1.1 8.8.8.8" ipv4.ignore-auto-dns yes ipv4.dhcp-hostname ""
```

Restart połączenia:

```
sudo nmcli connection down "netplan-eno1"
sudo nmcli connection up "netplan-eno1"
```

### 6. Sprawdź efekt

```
ip a
```

Oczekiwany wynik:

```
inet 192.168.0.50/24
```
