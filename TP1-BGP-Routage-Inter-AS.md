# R3.02 — TP1 : Routage Inter-AS avec BGP

**Objectif technique :** Déployer un routage dynamique complet sous GNS3 en comparant OSPFv2, eBGP pur et une architecture hybride iBGP/eBGP avec filtrage (`route-map`), ingénierie de trafic (`LOCAL_PREFERENCE`) et résilience via `Loopback0`.

## Carte mentale du TP

```mermaid
mindmap
  root((R3.02 - TP1 BGP))
    Topologie et Adressage
      4 Routeurs Cisco R1 R2 R3 R4
      3 VPCS PC1 PC2 PC3
      6 sous-reseaux /24
      Liens redondants R4-R2 et R4-R3
    Phase 1 OSPF Area 0
      IGP etat de liens AD 110
      passive-interface sur LAN
      Convergence interne de reference
    Phase 2 Full eBGP
      AS distincts 65100 a 65103
      AD 20 et modification NEXT_HOP
      Construction automatique AS_PATH
    Phase 3 Hybride iBGP et eBGP
      AS 65100 interne R1 R2 R4
      AS 65103 externe R3
      OSPF interne requis
      Full-Mesh ou Route Reflector
      next-hop-self en bordure
    Politiques de routage
      Filtrage sortant R4 vers R2
      ip prefix-list et route-map deny 10 permit 20
      Ingenierie entrante sur R3
      LOCAL_PREFERENCE 200 via R4
    Resilience et Depannage
      Panne Fa1/0 sur R2
      Hold Time 180s et TCP 179
      Peering sur Loopback0
      update-source Loopback0 et ebgp-multihop
```

## Plan d'adressage & Paramètres

### Adressage IP de la topologie initiale et redondée

| Équipement | Interface | Adresse IP / Masque | Rôle / Voisin | AS (Full eBGP) | AS (Hybride) |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **R4** | `Fa1/0` | `10.10.10.254/24` | LAN PC1 (`10.10.10.1/24`) | 65100 | 65100 |
| **R4** | `Fa0/0` | `172.16.2.2/24` | Vers R1 `Fa0/0` | 65100 | 65100 |
| **R4** | `Fa2/0` *(ajout)* | `172.16.4.1/24` | Vers R2 `Fa3/0` (maillage iBGP) | — | 65100 |
| **R4** | `Fa3/0` *(ajout)* | `192.168.3.1/24` | Vers R3 `Fa2/0` (eBGP direct) | — | 65100 |
| **R4** | `Loopback0` | `4.4.4.4/32` | Router-ID / Peering résilient | 65100 | 65100 |
| **R1** | `Fa0/0` | `172.16.2.1/24` | Vers R4 `Fa0/0` | 65101 | 65100 |
| **R1** | `Fa1/0` | `192.168.1.1/24` | Vers R2 `Fa1/0` | 65101 | 65100 |
| **R1** | `Loopback0` | `1.1.1.1/32` | Router-ID / Peering résilient | 65101 | 65100 |
| **R2** | `Fa1/0` | `192.168.1.2/24` | Vers R1 `Fa1/0` | 65102 | 65100 |
| **R2** | `Fa0/0` | `192.168.2.1/24` | Vers R3 `Fa0/0` | 65102 | 65100 |
| **R2** | `Fa2/0` | `10.20.20.254/24` | LAN PC2 (`10.20.20.1/24`) | 65102 | 65100 |
| **R2** | `Fa3/0` *(ajout)* | `172.16.4.2/24` | Vers R4 `Fa2/0` (maillage iBGP) | — | 65100 |
| **R2** | `Loopback0` | `2.2.2.2/32` | Router-ID / Peering résilient | 65102 | 65100 |
| **R3** | `Fa0/0` | `192.168.2.2/24` | Vers R2 `Fa0/0` | 65103 | 65103 |
| **R3** | `Fa1/0` | `172.16.1.254/24` | LAN PC3 (`172.16.1.1/24`) | 65103 | 65103 |
| **R3** | `Fa2/0` *(ajout)* | `192.168.3.2/24` | Vers R4 `Fa3/0` (eBGP direct) | — | 65103 |
| **R3** | `Loopback0` | `3.3.3.3/32` | Router-ID | 65103 | 65103 |

### Synthèse des paramètres protocolaires

| Protocole / Mécanisme | Distance Administrative | Valeurs clés | Comportement marquant |
| :--- | :---: | :--- | :--- |
| **OSPFv2** | 110 | Area 0, `passive-interface` sur LAN | Fournit la joignabilité interne et des Loopbacks dans l'AS 65100 |
| **eBGP** | 20 | Port TCP 179, `Keepalive` 60s / `Hold` 180s | Réécrit `NEXT_HOP` et préfixe son AS dans `AS_PATH` |
| **iBGP** | 200 | `LocPrf` par défaut = 100 | Split-Horizon strict (pas de réannonce iBGP -> iBGP), ne change pas `NEXT_HOP` |
| **Best Path BGP** | — | 1. Weight -> 2. Local Pref -> 3. Originate -> 4. AS_PATH | Plus `Weight` / `Local Preference` est grand, plus le chemin est préféré |

## Configurations & Commandes clés

### 1. Base IGP OSPF interne (AS 65100 : R1, R2, R4)

```cisco
! Exemple sur R4 (adapter les réseaux sur R1 et R2)
interface Loopback0
 ip address 4.4.4.4 255.255.255.255
!
router ospf 1
 router-id 4.4.4.4
 passive-interface FastEthernet1/0
 network 4.4.4.4 0.0.0.0 area 0
 network 172.16.2.0 0.0.0.255 area 0
 network 172.16.4.0 0.0.0.255 area 0
```

### 2. Architecture hybride iBGP (AS 65100) + eBGP (AS 65103)

```cisco
! Sur R2 (routeur de bordure AS 65100 vers R3 AS 65103)
router bgp 65100
 bgp router-id 2.2.2.2
 neighbor 192.168.1.1 remote-as 65100
 neighbor 192.168.1.1 next-hop-self
 neighbor 172.16.4.1 remote-as 65100
 neighbor 172.16.4.1 next-hop-self
 neighbor 192.168.2.2 remote-as 65103
 network 10.20.20.0 mask 255.255.255.0

! Option alternative au full-mesh sur R1 (Route Reflector)
router bgp 65100
 neighbor 172.16.2.2 route-reflector-client
 neighbor 192.168.1.2 route-reflector-client
```

### 3. Filtrage d'annonce BGP sortant (empêcher R4 d'annoncer `10.10.10.0/24` à R2)

```cisco
ip prefix-list NET_PC1 seq 5 permit 10.10.10.0/24
!
route-map DENY_PC1_TO_R2 deny 10
 match ip address prefix-list NET_PC1
!
route-map DENY_PC1_TO_R2 permit 20
!
router bgp 65100
 neighbor 172.16.4.2 route-map DENY_PC1_TO_R2 out
!
! Rafraîchissement sans coupure TCP :
! R4# clear ip bgp 172.16.4.2 soft out
```

### 4. Ingénierie de trafic via `LOCAL_PREFERENCE` sur R3 (préférer R4 pour joindre PC1)

```cisco
ip prefix-list PREF_PC1 seq 5 permit 10.10.10.0/24
!
route-map PREFER_VIA_R4 permit 10
 match ip address prefix-list PREF_PC1
 set local-preference 200
!
route-map PREFER_VIA_R4 permit 20
!
router bgp 65103
 neighbor 192.168.3.1 route-map PREFER_VIA_R4 in
!
! R3# clear ip bgp * soft in
```

### 5. Peering BGP résilient via `Loopback0` (contournement panne `Fa1/0` sur R2)

```cisco
! Sur R1 (symétrique sur R2 vers 1.1.1.1)
router bgp 65100
 no neighbor 192.168.1.2 remote-as 65100
 neighbor 2.2.2.2 remote-as 65100
 neighbor 2.2.2.2 update-source Loopback0
 neighbor 2.2.2.2 next-hop-self
 ! En cas de session eBGP multi-sauts :
 ! neighbor 2.2.2.2 ebgp-multihop 3
```

### 6. Commandes de vérification & diagnostic

```cisco
show ip bgp summary
show ip bgp
show ip route bgp
show ip route 10.10.10.0
debug ip bgp
```

## Points d'attention & Dépannage

1. **Trois pièges classiques de l'iBGP qui bloquent le routage :**
   - **Absence d'IGP interne** : sans OSPF (ou routes statiques) dans l'AS 65100, les pairs non directement connectés ne peuvent ni ouvrir TCP/179 ni résoudre les `NEXT_HOP`.
   - **Split-Horizon iBGP** : un routeur ne réannonce jamais une route iBGP à un autre pair iBGP -> imposer un **Full-Mesh iBGP** ou un **Route Reflector**.
   - **`NEXT_HOP` inchangé entre eBGP et iBGP** : la route externe apparaît `*` (valide) mais pas `>` (meilleure) tant que le routeur de bordure n'applique pas `neighbor <IP> next-hop-self`.
2. **Oubli du `permit` final dans une `route-map`** : une `route-map` se termine par un `deny` implicite ; sans la séquence `permit 20` vide, toutes les autres routes BGP sont bloquées.
3. **Panne d'interface physique (`Fa1/0` en `shutdown` sur R2)** :
   - **Symptôme** : expiration après le `Hold Time` (180 s), session bloquée en `Idle`/`Active`, `debug ip bgp` affiche `open failed: Connection timed out`.
   - **Cause** : la session BGP était liée à l'IP physique `192.168.1.2` de l'interface tombée, empêchant toute reconvergence malgré un chemin alternatif via R4.
   - **Résolution** : basculer le peering sur `Loopback0` annoncée dans OSPF avec `update-source Loopback0` (et `ebgp-multihop` en eBGP).
