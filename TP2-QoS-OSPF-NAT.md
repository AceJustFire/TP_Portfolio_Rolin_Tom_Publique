# R3.01 — TP2 : Qualité de Service (QoS), OSPF et NAT

**Objectif technique :** Mettre en œuvre le modèle DiffServ/MQC (classification, marquage IPP/DSCP, ordonnancement LLQ et CBWFQ) sur un réseau multi-routeurs OSPF avec passerelle NAT et routeur Wi-Fi privé.

## Carte mentale du TP

```mermaid
mindmap
  root((R3.01 - TP2 QoS OSPF NAT))
    Topologie Multi-Routeurs
      Regle adressage 10.xy.0.0/16
      R1 Batiment A et R3 Batiment B
      R2 coeur OSPF Area 0
      R4 Wi-Fi WRT300N en NAT PAT
      R5 passerelle WAN vers 174.34.80.0/24
    Asymetrie NAT sur R4
      Sortant Laptop vers WAN OK via table NAT
      Entrant WAN vers Laptop bloque
      Reseau 10.4.0.0/16 non annonce en OSPF
      Absence de regle Port Forwarding
    Modele DiffServ et MQC
      Classification via ACL standard ou etendue
      Marquage au plus pres de la source sur R2
      Ordonnancement sur lien congestionne R5 WAN
      Une seule policy-map par interface et par sens
    Marquage IPP vs DSCP
      IP Precedence 3 bits 0 a 7
      IPP 5 donne ToS 0xA0 equivalent CS5
      DSCP 6 bits 0 a 63
      DSCP AF31 donne ToS 0x68 et EF vaut 46
    Ordonnancement LLQ vs CBWFQ
      LLQ priority percent file stricte temps reel
      CBWFQ bandwidth percent bande passante garantie
      Trafic non marque dans class-default fair-queue
```

## Plan d'adressage & Tableau de correspondance QoS

### Adressage de la topologie (`10.xy.0.0/16` entre `Rx` et `Ry`)

| Équipement | Interfaces & IP | Rôle / Routage |
| :--- | :--- | :--- |
| **PC1 (Bât. A)** | `Fa0` : `10.1.0.101/16` | Passerelle `10.1.0.1` (`R1 Gig0/1`) |
| **R1 (Bât. A)** | `Gig0/1` : `10.1.0.1/16` \| `Gig0/0` : `10.12.0.1/16` | OSPF Area 0 (`10.1.0.0`, `10.12.0.0`) |
| **R2 (Cœur)** | `Gig0/1` : `10.12.0.2` \| `Gig0/0` : `10.23.0.2` \| `Gig0/2` : `10.25.0.2` | OSPF Area 0 + **Classification & Marquage** (`input Gig0/1`) |
| **R3 (Bât. B)** | `Gig0/1` : `10.23.0.3/16` \| `Gig0/0` : `10.34.0.3/16` | OSPF Area 0 (`10.23.0.0`, `10.34.0.0`) |
| **PC2, PC3, PC4** | `10.34.0.102`, `.103`, `.104/16` | Passerelle `10.34.0.3` (`R3 Gig0/0`) |
| **R4 (WRT300N)** | WAN : `10.34.0.4/16` (GW `10.34.0.3`) \| LAN : `10.4.0.1/16` | Wi-Fi SSID `R4` WPA2-PSK AES, DHCP + NAT PAT |
| **R5 (Passerelle)** | `Gig0/0` : `10.25.0.5/16` \| `Gig0/1` WAN : `174.34.80.5/24` | OSPF sur `10.25.0.0/16` + **Ordonnancement** (`output Gig0/1`) |
| **Serveurs** | Interne : `10.25.0.100/16` \| Web distant : `174.34.80.100/24` | GW respectives `10.25.0.5` et `174.34.80.5` |

### Comparatif des deux mises en place QoS (IPP/LLQ vs DSCP/CBWFQ)

| Critère | Scénario 1 : Priorisation Réseau (Bât. A / VLAN 10) | Scénario 2 : Priorisation Applicative (HTTP) |
| :--- | :--- | :--- |
| **Classification** | ACL standard IP source (`10.1.0.0/16` ou `10.10.0.0/16`) | ACL étendue protocole/port (`permit tcp any any eq 80`) |
| **Marquage** | `set precedence 5` (IPP 5, 3 bits -> ToS `0xA0`) | `set dscp af31` (DSCP 26, 6 bits -> ToS `0x68`) |
| **File de sortie** | **LLQ** : `priority percent 20` (priorité stricte plafonnée) | **CBWFQ** : `bandwidth percent 30` (garantie minimale) |
| **Usage typique** | Flux temps réel (VoIP) ou site prioritaire | Applications critiques (Web/HTTP, bases de données) |

## Configurations & Commandes clés

### 1. Scénario IPP 5 + LLQ (Marquage sur `R2`, Ordonnancement sur `R5`)

```cisco
! === Sur R2 : Classification & Marquage en entrée (au plus près de la source) ===
access-list 1 permit 10.1.0.0 0.0.255.255
!
class-map match-all MATCHA
 match access-group 1
!
policy-map SETA
 class MATCHA
  set precedence 5
!
interface GigabitEthernet0/1
 service-policy input SETA

! === Sur R5 : File stricte LLQ 20% en sortie vers Internet ===
class-map match-all MATCH5
 match precedence 5
!
policy-map SETAPRIORITY20
 class MATCH5
  priority percent 20
 class class-default
  fair-queue
!
interface GigabitEthernet0/1
 service-policy output SETAPRIORITY20
```

### 2. Scénario applicatif HTTP + DSCP AF31 + CBWFQ

```cisco
! === Sur R2 : Classification TCP/80 & Marquage DSCP AF31 ===
ip access-list extended ACL_HTTP
 permit tcp any any eq 80
!
class-map match-all CLASS_HTTP
 match access-group name ACL_HTTP
!
policy-map MARK_HTTP
 class CLASS_HTTP
  set dscp af31
!
interface GigabitEthernet0/1
 service-policy input MARK_HTTP

! === Sur R5 : Garantie de bande passante CBWFQ 30% en sortie ===
class-map match-all MATCH_AF31
 match dscp af31
!
policy-map BW_WEB
 class MATCH_AF31
  bandwidth percent 30
!
interface GigabitEthernet0/1
 service-policy output BW_WEB
```

### 3. Commandes de vérification

```cisco
show policy-map interface GigabitEthernet0/1
show class-map
show access-lists
```

## Points d'attention & Dépannage

1. **Pourquoi un client Wi-Fi derrière `R4` (`10.4.0.x`) pingue l'extérieur mais pas l'inverse ?**
   - En sortant, le NAT Overload (PAT) de `R4` crée une entrée dynamique associant `10.4.0.x` à l'IP WAN `10.34.0.4`, ce qui permet le retour de l'`Echo Reply`.
   - En entrant, `R4` n'annonce pas `10.4.0.0/16` dans OSPF (aucune route côté `R3`) et rejette toute connexion non sollicitée faute de règle de *Port Forwarding*.
2. **Une seule `service-policy` par interface et par direction** : appliquer une nouvelle `policy-map` en `input` ou `output` sur une interface remplace la précédente ; pour combiner plusieurs critères, regrouper toutes les `class` dans une seule `policy-map`.
3. **Vérification du champ ToS** : en mode Simulation Packet Tracer, vérifier la valeur hexadécimale du champ ToS dans l'en-tête IP sortant (`0xA0` pour `IPP 5`, `0x68` pour `DSCP AF31`) et l'incrémentation de `packets matched` dans `show policy-map interface`.
4. **Ne jamais marquer en sortie du lien WAN seul** : respecter la séparation MQC (marquage en entrée côté LAN/cœur, ordonnancement en sortie sur l'interface congestionnée).
