# R3.01 — TP1 : Architecture Campus 3 Couches, VLAN, HSRP et OSPF

**Objectif technique :** Déployer un réseau de campus redondant à 3 couches (Accès 2960, Distribution 3560/3650, Cœur 3560) avec routage inter-VLAN HSRP, routage dynamique OSPF Area 0, NAT Overload et extension QoS vers Internet.

## Carte mentale du TP

```mermaid
mindmap
  root((R3.01 - TP1 Campus 3 Couches))
    Couche Acces ASW 2960
      Ports PC en mode access
      Batiment A VLAN 10 et VLAN 20
      Batiment B VLAN 50 et VLAN 60
      Liens montants redondants en trunk 802.1Q
    Couche Distribution DSW L3
      Activation ip routing
      Encapsulation dot1q avant mode trunk
      SVI et redondance HSRP avec preempt
      Partage de charge priorite 105 et 95
      Separation ports trunk et ports routes /30
    Couche Coeur CSW L3
      Interfaces no switchport en /30
      Lien inter-coeur CSW1 vers CSW2
      OSPF Area 0 sur 10.0.0.0/8
    Sortie Internet et Services
      Route statique par defaut vers WAN
      default-information originate dans OSPF
      NAT Overload PAT via ACL 1
      Relais DHCP centralise ip helper-address
    Variante Examen 1 Batiment
      Conservation Batiment A VLAN 10 et 20
      Suppression Batiment B VLAN 50 et 60
      Priorisation QoS Batiment A sur WAN
```

## Plan d'adressage & Paramètres

### Terminaux, VLAN et passerelles virtuelles HSRP

| Terminaux | Bâtiment & VLAN | Adresses IP (`/16`) | VIP HSRP | DSW Actif (Prio 105) / Secours (Prio 95) |
| :--- | :--- | :--- | :---: | :--- |
| **PC1 & PC3** | Bâtiment A — VLAN 10 | `10.10.0.10` & `10.10.0.30` | `10.10.0.1` | DSW1 (`.0.100`) / DSW2 (`.0.200`) |
| **PC2 & PC4** | Bâtiment A — VLAN 20 | `10.20.0.20` & `10.20.0.40` | `10.20.0.1` | DSW2 (`.0.200`) / DSW1 (`.0.100`) |
| **PC5 & PC7** | Bâtiment B — VLAN 50 | `10.50.0.50` & `10.50.0.70` | `10.50.0.1` | DSW3 (`.0.100`) / DSW4 (`.0.200`) |
| **PC6 & PC8** | Bâtiment B — VLAN 60 | `10.60.0.60` & `10.60.0.80` | `10.60.0.1` | DSW4 (`.0.200`) / DSW3 (`.0.100`) |
| **Server-PT Web** | Réseau externe | `203.0.113.10/24` | `203.0.113.1` | Internet-Router `Gig0/0` |

### Liens routés point-à-point (`/30`, `no switchport`)

| Liaison | Équipement A (Interface / IP) | Équipement B (Interface / IP) |
| :--- | :--- | :--- |
| **DSW1 <-> CSW1 / CSW2** | `Gig1/0/23` (`10.0.1.2`) & `Gig1/0/24` (`10.0.2.2`) | CSW1 `Gig1/0/1` (`10.0.1.1`) & CSW2 `Gig1/0/1` (`10.0.2.1`) |
| **DSW2 <-> CSW1 / CSW2** | `Gig1/0/23` (`10.0.3.2`) & `Gig1/0/24` (`10.0.4.2`) | CSW1 `Gig1/0/2` (`10.0.3.1`) & CSW2 `Gig1/0/2` (`10.0.4.1`) |
| **DSW3 <-> CSW1 / CSW2** | `Gig1/0/23` (`10.0.5.2`) & `Gig1/0/24` (`10.0.6.2`) | CSW1 `Gig1/0/3` (`10.0.5.1`) & CSW2 `Gig1/0/3` (`10.0.6.1`) |
| **DSW4 <-> CSW1 / CSW2** | `Gig1/0/23` (`10.0.7.2`) & `Gig1/0/24` (`10.0.8.2`) | CSW1 `Gig1/0/4` (`10.0.7.1`) & CSW2 `Gig1/0/4` (`10.0.8.1`) |
| **CSW1 <-> CSW2** | CSW1 `Gig1/0/10` (`10.0.9.1/30`) | CSW2 `Gig1/0/10` (`10.0.9.2/30`) |
| **CSW1 / CSW2 <-> Internet** | CSW1 `Gig1/0/20` (`10.0.0.2`) & CSW2 `Gig1/0/20` (`10.0.0.6`) | Router `Gig0/2` (`10.0.0.1`) & `Gig0/1` (`10.0.0.5`) |

## Configurations & Commandes clés

### 1. Couche d'Accès (`ASW1` / `ASW2` — Switch 2960)

```cisco
vlan 10
 name VLAN10
vlan 20
 name VLAN20
!
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
!
interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
 no shutdown
!
interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 no shutdown
```

### 2. Couche de Distribution (`DSW1` — Actif VLAN 10 / Secours VLAN 20)

```cisco
hostname DSW1
ip routing
vlan 10
 name VLAN10
vlan 20
 name VLAN20
!
interface range gigabitEthernet 1/0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
!
interface vlan 10
 ip address 10.10.0.100 255.255.0.0
 standby 10 ip 10.10.0.1
 standby 10 priority 105
 standby 10 preempt
 ! Option DHCP centralisé : ip helper-address 10.0.10.2
 no shutdown
!
interface vlan 20
 ip address 10.20.0.100 255.255.0.0
 standby 20 ip 10.20.0.1
 standby 20 priority 95
 standby 20 preempt
 no shutdown
!
interface GigabitEthernet1/0/23
 no switchport
 ip address 10.0.1.2 255.255.255.252
 no shutdown
!
interface GigabitEthernet1/0/24
 no switchport
 ip address 10.0.2.2 255.255.255.252
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.255.255.255 area 0
```

### 3. Couche Cœur (`CSW1`) & Routeur Internet (OSPF + NAT Overload)

```cisco
! --- CSW1 (adapter les IP pour CSW2 avec router-id 2.2.2.2) ---
hostname CSW1
ip routing
interface range GigabitEthernet1/0/1 - 4, GigabitEthernet1/0/10, GigabitEthernet1/0/20
 no switchport
 no shutdown
!
interface GigabitEthernet1/0/1
 ip address 10.0.1.1 255.255.255.252
! (... idem Gig1/0/2 à 1/0/4, Gig1/0/10 en 10.0.9.1/30, Gig1/0/20 en 10.0.0.2/30)
router ospf 1
 router-id 2.2.2.1
 network 10.0.0.0 0.255.255.255 area 0

! --- Internet-Router (2911) ---
interface GigabitEthernet0/1
 ip address 10.0.0.5 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/2
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
 no shutdown
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.0
 ip nat outside
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0
router ospf 1
 router-id 0.0.0.1
 network 10.0.0.0 0.255.255.255 area 0
 default-information originate
!
access-list 1 permit 10.0.0.0 0.255.255.255
ip nat inside source list 1 interface GigabitEthernet0/0 overload
```

### 4. Commandes de validation

```cisco
show vlan brief
show interfaces trunk
show standby brief
show ip ospf neighbor
show ip route ospf
show ip nat translations
```

## Points d'attention & Dépannage

1. **Commande `switchport mode trunk` refusée sur Cisco 3560** : contrairement aux switchs 2960 (802.1Q natif), les commutateurs multicouches 3560 exigent d'exécuter `switchport trunk encapsulation dot1q` **avant** `switchport mode trunk`.
2. **SVI (`interface vlan X`) bloquée en `down/down`** : les VLAN doivent impérativement être créés dans la base locale du DSW (`vlan 10`, etc.) et au moins un port actif/trunk doit les autoriser.
3. **Conflit entre ports L2 et L3 sur DSW** : séparer rigoureusement les plages de ports (`Gig1/0/1-2` en trunk vers l'accès, `Gig1/0/23-24` en `no switchport` vers le cœur) pour éviter d'écraser les trunks par inadvertance.
4. **Absence d'accès Internet malgré un routage interne fonctionnel** : vérifier la propagation de la route externe `O*E2 0.0.0.0/0` (`default-information originate` + route statique sur `Internet-Router`) et le bon positionnement de `ip nat inside` / `ip nat outside`.
5. **Test de bascule HSRP** : couper le lien `ASW1 <-> DSW1` ou éteindre `DSW1` ; `DSW2` doit reprendre instantanément la VIP (`10.10.0.1`) et le retour de `DSW1` doit restaurer son rôle actif grâce à `standby X preempt`.
