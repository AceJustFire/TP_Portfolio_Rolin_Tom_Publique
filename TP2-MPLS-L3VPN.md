# R3.02 — TP2 : Backbone Opérateur MPLS / L3VPN

**Objectif technique :** Déployer un backbone opérateur MPLS (OSPF + LDP + MP-BGP VPNv4) interconnectant de manière étanche deux clients multi-sites (`VRF BLUE` et `VRF RED`) à travers des routeurs PE et P.

## Carte mentale du TP

```mermaid
mindmap
  root((R3.02 - TP2 MPLS L3VPN))
    Architecture Operateur
      PE1 et PE2 bordure VRF et MP-BGP
      R1-P R2-P R3-P coeur commutation LDP
      Clients CE BLUE-R1 BLUE-R2 RED-R1 RED-R2
      Postes VPCS PC1 PC2 PC3 PC4
    Couche 1 Underlay IGP
      Loopback0 /32 sur chaque routeur coeur
      Liens backbone 10.10.xx.0/30
      OSPF Area 0 pour joignabilite Loopbacks
    Couche 2 Transport MPLS LDP
      Activation ip cef et mpls ip
      Plages labels 100 a 599 par routeur
      Tables LIB et LFIB Push Swap Pop
      Penultimate Hop Popping sur R3-P
    Couche 3 Isolation VRF
      VRF BLUE RD 100-100 RT 100-1000
      VRF RED RD 200-200 RT 200-2000
      Interfaces PE-CE associees aux VRF
      Routes statiques par VRF vers LAN clients
    Couche 4 Overlay MP-BGP VPNv4
      iBGP AS 65000 entre PE1 et PE2
      update-source Loopback0
      address-family vpnv4 et send-community both
      Redistribution connected et static par VRF
    Validation et Etancheite
      Ping intra-VPN PC1-PC3 et PC2-PC4 OK
      Ping inter-VPN PC1-PC4 host unreachable
      Double empilement label transport et label VPN
```

## Plan d'adressage & Paramètres MPLS / VRF

### Backbone opérateur (OSPF Area 0 & LDP)

| Routeur | Rôle | Loopback0 (`/32`) | Plage Labels LDP | Liaisons Backbone (`/30`) |
| :--- | :--- | :---: | :---: | :--- |
| **PE1** | Provider Edge | `1.1.1.1` | `100 - 199` | `Fa0/0` : `10.10.12.1` vers R1-P |
| **R1-P** | Provider Core | `2.2.2.2` | `200 - 299` | `Fa0/0` : `10.10.12.2` (PE1) / `Fa1/0` : `10.10.23.1` (R2-P) |
| **R2-P** | Provider Core | `3.3.3.3` | `300 - 399` | `Fa0/0` : `10.10.23.2` (R1-P) / `Fa1/0` : `10.10.34.1` (R3-P) |
| **R3-P** | Provider Core | `4.4.4.4` | `400 - 499` | `Fa0/0` : `10.10.34.2` (R2-P) / `Fa1/0` : `10.10.45.1` (PE2) |
| **PE2** | Provider Edge | `5.5.5.5` | `500 - 599` | `Fa0/0` : `10.10.45.2` vers R3-P |

### Clients VPN, VRF et réseaux locaux

| Client / VRF | RD | Route-Target (Import/Export) | Site & Routeur CE | Liaison PE–CE (`/30`) | LAN Client (`/24`) & Hôte |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **BLUE** | `100:100` | `100:1000` | Site 1 — `BLUE-R1` | PE1 `Fa1/0` `.1` — CE `.2` (`192.168.10.0/30`) | `192.168.1.0/24` (GW `.254`, PC1 `.1`) |
| **BLUE** | `100:100` | `100:1000` | Site 2 — `BLUE-R2` | PE2 `Fa1/0` `.1` — CE `.2` (`192.168.20.0/30`) | `192.168.2.0/24` (GW `.254`, PC3 `.1`) |
| **RED** | `200:200` | `200:2000` | Site 1 — `RED-R1` | PE1 `Fa0/1` `.1` — CE `.2` (`192.168.30.0/30`) | `192.168.3.0/24` (GW `.254`, PC2 `.1`) |
| **RED** | `200:200` | `200:2000` | Site 2 — `RED-R2` | PE2 `Fa0/1` `.1` — CE `.2` (`192.168.40.0/30`) | `192.168.4.0/24` (GW `.254`, PC4 `.1`) |

## Configurations & Commandes clés

### 1. Underlay OSPF + MPLS/LDP (exemple PE1 et routeurs P)

```cisco
! Sur PE1 (adapter Loopback, plages labels et interfaces sur R1-P, R2-P, R3-P, PE2)
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
!
interface FastEthernet0/0
 ip address 10.10.12.1 255.255.255.252
 mpls ip
 no shutdown
!
router ospf 1
 router-id 1.1.1.1
 network 1.1.1.1 0.0.0.0 area 0
 network 10.10.12.0 0.0.0.3 area 0
!
ip cef
mpls label range 100 199
mpls ldp router-id Loopback0 force
```

### 2. Création des VRF et raccordement PE–CE (exemple PE1)

```cisco
ip vrf BLUE
 rd 100:100
 route-target both 100:1000
!
ip vrf RED
 rd 200:200
 route-target both 200:2000
!
interface FastEthernet1/0
 description Liaison vers BLUE-R1
 ip vrf forwarding BLUE
 ip address 192.168.10.1 255.255.255.252
 no shutdown
!
interface FastEthernet0/1
 description Liaison vers RED-R1
 ip vrf forwarding RED
 ip address 192.168.30.1 255.255.255.252
 no shutdown
!
ip route vrf BLUE 192.168.1.0 255.255.255.0 192.168.10.2
ip route vrf RED 192.168.3.0 255.255.255.0 192.168.30.2
```

### 3. Overlay MP-BGP VPNv4 (exemple PE1, symétrique sur PE2 vers `1.1.1.1`)

```cisco
router bgp 65000
 bgp router-id 1.1.1.1
 no bgp default ipv4-unicast
 neighbor 5.5.5.5 remote-as 65000
 neighbor 5.5.5.5 update-source Loopback0
 !
 address-family vpnv4
  neighbor 5.5.5.5 activate
  neighbor 5.5.5.5 send-community both
 exit-address-family
 !
 address-family ipv4 vrf BLUE
  redistribute connected
  redistribute static
 exit-address-family
 !
 address-family ipv4 vrf RED
  redistribute connected
  redistribute static
 exit-address-family
```

### 4. Configuration type d'un routeur client CE (`BLUE-R1`)

```cisco
interface FastEthernet0/0
 ip address 192.168.10.2 255.255.255.252
 no shutdown
!
interface FastEthernet0/1
 ip address 192.168.1.254 255.255.255.0
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 192.168.10.1
```

### 5. Commandes de validation Backbone, LDP, MP-BGP et PHP

```cisco
! Underlay & MPLS
show ip ospf neighbor
show mpls ldp neighbor
show mpls label range
show mpls ldp bindings
show mpls forwarding-table

! MP-BGP & VRF
show ip bgp vpnv4 all summary
show ip bgp vpnv4 all labels
show ip route vrf BLUE
show ip route vrf RED

! Vérification du Penultimate Hop Popping (dépilement du label LDP sur R3-P)
traceroute vrf BLUE 192.168.2.254
```

## Points d'attention & Dépannage

1. **Erreur `% Invalid input detected` sur un nom d'interface (`Fa1/1` inexistant)** :
   - **Cause** : le slot matériel virtuel GNS3 ne possède pas ce port (ex. module mono-port `Fa1/0` + port `Fa0/1`), provoquant des erreurs en cascade en mode `(config)#`.
   - **Résolution** : toujours vérifier les noms exacts via `show ip interface brief` avant d'appliquer les VRF.
2. **Adresse IP effacée après `ip vrf forwarding <VRF>`** :
   - **Cause** : comportement natif de Cisco IOS pour éviter les conflits entre la table globale et la VRF.
   - **Résolution** : toujours saisir `ip vrf forwarding` **avant** `ip address` et `no shutdown`.
3. **Session MP-BGP établie mais `State/PfxRcd` bloqué à `0`** :
   - **Cause A** : interface PE–CE en état `down` -> routes connectées/statiques VRF inactives.
   - **Cause B** : oubli de `neighbor <IP> send-community both` sous `address-family vpnv4` -> les communautés étendues (Route Targets) ne sont pas transmises.
   - **Cause C** : oubli de `redistribute connected` et `redistribute static` sous `address-family ipv4 vrf <NOM>`.
4. **Session MP-BGP bloquée en `Idle` ou `Active`** :
   - **Résolution** : tester `ping 5.5.5.5 source loopback 0` (vérifier OSPF) et confirmer la présence de `neighbor <IP> update-source Loopback0` sur les deux PE.
