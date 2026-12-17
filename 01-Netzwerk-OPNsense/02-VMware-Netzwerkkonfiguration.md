# OPNsense – VMware-Netzwerkkonfiguration

## 1. Ziel

Einrichtung der virtuellen Netzwerke in VMware Workstation für den Aufbau einer getrennten Laborumgebung.

Die OPNsense-VM erhält zwei Netzwerkschnittstellen:

- WAN: Verbindung über VMware NAT
- LAN: Internes Host-only-Netzwerk für die HomeLab-Systeme

## 2. Virtuelle Netzwerke

| Eigenschaft | WAN | LAN |
|---|---|---|
| VMware-Netzwerk | VMnet8 | VMnet2 |
| Netzwerktyp | NAT | Host-only |
| Verwendung | Verbindung nach außen über die Host-IP | Internes HomeLab-Netzwerk |
| IPv4-Netz | Wird durch VMware-NAT verwaltet | 10.10.10.0/24 |
| DHCP | VMware-NAT-Konfiguration | Deaktiviert |

## 3. LAN-Netzwerk VMnet2

Für das interne HomeLab wurde ein eigenes Host-only-Netzwerk eingerichtet.

**Netzwerkparameter:**

| Eigenschaft | Wert |
|---|---|
| Netzwerk | 10.10.10.0/24 |
| Subnetzmaske | 255.255.255.0 |
| DHCP-Server | Deaktiviert |
| Host-Adapter | Aktiviert |

Der virtuelle Windows-Netzwerkadapter `VMware Network Adapter VMnet2` wurde manuell konfiguriert:

| Eigenschaft | Wert |
|---|---|
| IPv4-Adresse | 10.10.10.2 |
| Subnetzmaske | 255.255.255.0 |
| Standardgateway | Nicht eingetragen |
| DNS-Server | Nicht eingetragen |

Die geplante LAN-Adresse der OPNsense-Firewall lautet `10.10.10.1`.

## 4. Geplanter IP-Adressplan

| System | Geplante IPv4-Adresse | Funktion |
|---|---|---|
| OPNsense | 10.10.10.1 | Firewall und Gateway |
| Windows-Host-Adapter VMnet2 | 10.10.10.2 | Zugriff vom Host auf das Lab |
| Ubuntu Server | 10.10.10.10 | Linux-Server |
| Windows Server | 10.10.10.20 | Windows-Server und Active Directory |

## 5. Geplante Netzwerkstruktur

```text
Internet
   |
   |
VMware NAT (VMnet8)
   |
   |
OPNsense Firewall
   |
   |
LAN (VMnet2)
10.10.10.0/24
   |
   +---- Windows-Host-Adapter
   |     10.10.10.2
   |
   +---- Ubuntu Server
   |     10.10.10.10
   |
   +---- Windows Server
         10.10.10.20
```

## 6. Aktueller Stand

- VMnet8 als NAT-Netzwerk vorgesehen.
- VMnet2 als Host-only-Netzwerk eingerichtet.
- DHCP für VMnet2 deaktiviert.
- Host-Adapter VMnet2 aktiviert und manuell konfiguriert.
- IP-Adressplan für das HomeLab festgelegt.

**Hinweis:** Die geplanten IP-Adressen der virtuellen Server und die LAN-Adresse der OPNsense-Firewall sind noch nicht vollständig eingerichtet oder getestet.

**Status:** VMware-Netzwerke vorbereitet
