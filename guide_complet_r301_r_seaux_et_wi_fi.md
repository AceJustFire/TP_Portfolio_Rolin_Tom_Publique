# MODULE R301 — BUT RÉSEAUX & TÉLÉCOMMUNICATIONS (IUT DE BÉTHUNE)

**Dossier Complet & Mémo CTP : Réseaux de Campus, QoS et Wi-Fi Cisco**  
**Étudiant :** Rolin Tom  
**Contenu :** TP1 Réseaux (2 Bâtiments & Version Examen 1 Bâtiment), TP2 QoS, TP1 Wi-Fi Autonome (C887VAW), TP2 Wi-Fi Centralisé (WLC 2504)

> **Présentation du document :** Ce guide réunit l'ensemble des architectures, plans d'adressage, configurations IOS/AireOS corrigées, explications théoriques et procédures de dépannage matériel pour les quatre travaux pratiques du module R301.

---

## PARTIE 1 — TP1 Réseaux : Architecture 3 Couches, VLAN, HSRP & OSPF

> *Note : Pensez à exporter le schéma de topologie depuis votre document Word et à le placer dans un dossier `images/` sur votre dépôt GitHub.*  
> `<img width="995" height="539" alt="image" src="https://github.com/user-attachments/assets/35066415-febb-49e6-8c22-0ba4a5f0eb38" />
`

### 1.1. Plan d'adressage des terminaux et passerelles HSRP (Architecture 2 Bâtiments)

L'architecture repose sur trois niveaux : **Accès** (commutateurs 2960 reliés aux PC), **Distribution** (commutateurs multicouches 3560 assurant le routage inter-VLAN et la redondance HSRP) et **Cœur** (commutateurs 3560 interconnectant les bâtiments et le routeur Internet). La priorité HSRP par défaut vaut `100` : chaque DSW est configuré en actif (`105`) sur un VLAN et en secours (`95`) sur l'autre avec `preempt` pour assurer un partage de charge.

| Terminaux | Bâtiment & VLAN | Adresses IP / Masque | Passerelle Virtuelle HSRP | DSW Actif (Prio 105) / Secours (Prio 95) |
| :--- | :--- | :--- | :--- | :--- |
| **PC1 & PC3** | Bâtiment A — VLAN 10 | `10.10.0.10/16` & `10.10.0.30/16` | `10.10.0.1` (Groupe 10) | DSW1 (`.0.100`) / DSW2 (`.0.200`) |
| **PC2 & PC4** | Bâtiment A — VLAN 20 | `10.20.0.20/16` & `10.20.0.40/16` | `10.20.0.1` (Groupe 20) | DSW2 (`.0.200`) / DSW1 (`.0.100`) |
| **PC5 & PC7** | Bâtiment B — VLAN 50 | `10.50.0.50/16` & `10.50.0.70/16` | `10.50.0.1` (Groupe 50) | DSW3 (`.0.100`) / DSW4 (`.0.200`) |
| **PC6 & PC8** | Bâtiment B — VLAN 60 | `10.60.0.60/16` & `10.60.0.80/16` | `10.60.0.1` (Groupe 60) | DSW4 (`.0.200`) / DSW3 (`.0.100`) |

### 1.2. Configuration de la couche d'accès (ASW1 à ASW4 — Switchs 2960)

Sur les switchs 2960, l'encapsulation 802.1Q est native : la commande `switchport mode trunk` s'applique directement. Les PC d'un même VLAN communiquent dès cette étape, mais le trafic inter-VLAN nécessite la couche 3 (DSW).

```cisco
! --- Configuration type ASW1 & ASW2 (Bâtiment A : VLAN 10 et 20) ---
enable
configure terminal
vlan 10
 name VLAN10
vlan 20
 name VLAN20
exit

interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
 no shutdown
exit

interface range gigabitEthernet 0/1 - 2
 switchport mode trunk
 no shutdown
exit
end
write

! --- Configuration type ASW3 & ASW4 (Bâtiment B : remplacer par VLAN 50 et VLAN 60) ---
```

### 1.3. Couche de distribution (DSW1 à DSW4) : Trunks, HSRP et liens routés

**Points techniques essentiels :**
1. Il faut obligatoirement créer les VLAN (`vlan 10`, etc.) sur les DSW pour que leurs interfaces SVI passent à l'état `up/up`.
2. Sur un switch L3 Cisco 3560, il faut exécuter `switchport trunk encapsulation dot1q` avant `switchport mode trunk`.
3. Les ports `Gig1/0/1-2` sont réservés aux trunks vers l'accès, tandis que `Gig1/0/23-24` sont basculés en ports routés (`no switchport`) vers le cœur.

```cisco
! --- Exemple complet sur DSW1 (Bâtiment A : Actif VLAN 10, Secours VLAN 20) ---
enable
configure terminal
hostname DSW1
ip routing

vlan 10
 name VLAN10
vlan 20
 name VLAN20
exit

interface range gigabitEthernet 1/0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
exit

interface vlan 10
 ip address 10.10.0.100 255.255.0.0
 no shutdown
 standby 10 ip 10.10.0.1
 standby 10 priority 105
 standby 10 preempt
exit

interface vlan 20
 ip address 10.20.0.100 255.255.0.0
 no shutdown
 standby 20 ip 10.20.0.1
 standby 20 priority 95
 standby 20 preempt
exit

interface GigabitEthernet1/0/23
 no switchport
 ip address 10.0.1.2 255.255.255.252
 no shutdown
exit

interface GigabitEthernet1/0/24
 no switchport
 ip address 10.0.2.2 255.255.255.252
 no shutdown
exit

router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.255.255.255 area 0
exit
end
write
```

**Réplication sur les autres DSW :** `DSW2` utilise les IP `.0.200`, priorités inversées (`95` sur VLAN 10, `105` sur VLAN 20), liens `10.0.3.2/30` et `10.0.4.2/30`, et `router-id 1.1.1.2`. `DSW3` et `DSW4` reprennent exactement le même modèle pour les VLAN 50 et 60 (`10.50.0.x` / `10.60.0.x`, passerelles `10.50.0.1` et `10.60.0.1`) avec les liens `10.0.5.2` à `10.0.8.2/30` et les `router-id 1.1.1.3` et `1.1.1.4`.

### 1.4. Plan complet des liens routés /30, couche cœur (CSW1-2) et routeur Internet

| Liaison point-à-point (/30) | Équipement A (Interface / IP) | Équipement B (Interface / IP) |
| :--- | :--- | :--- |
| **DSW1 ↔ CSW1 / CSW2** | DSW1 Gig1/0/23 (`10.0.1.2`) & Gig1/0/24 (`10.0.2.2`) | CSW1 Gig1/0/1 (`10.0.1.1`) & CSW2 Gig1/0/1 (`10.0.2.1`) |
| **DSW2 ↔ CSW1 / CSW2** | DSW2 Gig1/0/23 (`10.0.3.2`) & Gig1/0/24 (`10.0.4.2`) | CSW1 Gig1/0/2 (`10.0.3.1`) & CSW2 Gig1/0/2 (`10.0.4.1`) |
| **DSW3 ↔ CSW1 / CSW2** | DSW3 Gig1/0/23 (`10.0.5.2`) & Gig1/0/24 (`10.0.6.2`) | CSW1 Gig1/0/3 (`10.0.5.1`) & CSW2 Gig1/0/3 (`10.0.6.1`) |
| **DSW4 ↔ CSW1 / CSW2** | DSW4 Gig1/0/23 (`10.0.7.2`) & Gig1/0/24 (`10.0.8.2`) | CSW1 Gig1/0/4 (`10.0.7.1`) & CSW2 Gig1/0/4 (`10.0.8.1`) |
| **CSW1 ↔ CSW2** | CSW1 Gig1/0/10 (`10.0.9.1/30`) | CSW2 Gig1/0/10 (`10.0.9.2/30`) |
| **CSW1 / CSW2 ↔ Internet** | CSW1 Gig1/0/20 (`10.0.0.2`) & CSW2 Gig1/0/20 (`10.0.0.6`) | Router Gig0/2 (`10.0.0.1`) & Gig0/1 (`10.0.0.5`) |

```cisco
! --- Configuration de CSW1 (idem CSW2 avec les IP .1 de la colonne B et router-id 2.2.2.2) ---
enable
configure terminal
hostname CSW1
ip routing

interface range GigabitEthernet1/0/1 - 4 , GigabitEthernet1/0/10 , GigabitEthernet1/0/20
 no switchport
 no shutdown
exit

interface GigabitEthernet1/0/1
 ip address 10.0.1.1 255.255.255.252
interface GigabitEthernet1/0/2
 ip address 10.0.3.1 255.255.255.252
interface GigabitEthernet1/0/3
 ip address 10.0.5.1 255.255.255.252
interface GigabitEthernet1/0/4
 ip address 10.0.7.1 255.255.255.252
interface GigabitEthernet1/0/10
 ip address 10.0.9.1 255.255.255.252
interface GigabitEthernet1/0/20
 ip address 10.0.0.2 255.255.255.252
exit

router ospf 1
 router-id 2.2.2.1
 network 10.0.0.0 0.255.255.255 area 0
exit
end
write
```

```cisco
! --- Configuration Routeur Internet (Server-PT Web : 203.0.113.10/24, GW 203.0.113.1) ---
enable
configure terminal
hostname Internet-Router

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
exit

ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/0

router ospf 1
 router-id 0.0.0.1
 network 10.0.0.0 0.255.255.255 area 0
 default-information originate
exit

access-list 1 permit 10.0.0.0 0.255.255.255
ip nat inside source list 1 interface GigabitEthernet0/0 overload
```

> **Extension DHCP (bonus) :** si un serveur DHCP centralisé est ajouté (ex. `10.0.10.2`), ajouter `ip helper-address 10.0.10.2` sous chaque `interface vlan X` des DSW.

### 1.5. Tableaux de câblage détaillés (Version Examen / Bâtiment A)

**Couche Accès (PCs ↔ Switchs 2960-24TT)**

| Équipement A | Interface A | Câble | Interface B | Équipement B | Rôle / VLAN |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PC1 | Fa0 | Droit | Fa0/1 | ASW1 | Accès — VLAN 10 (`10.10.0.10/16`) |
| PC2 | Fa0 | Droit | Fa0/2 | ASW1 | Accès — VLAN 20 (`10.20.0.20/16`) |
| PC3 | Fa0 | Droit | Fa0/1 | ASW2 | Accès — VLAN 10 (`10.10.0.30/16`) |
| PC4 | Fa0 | Droit | Fa0/2 | ASW2 | Accès — VLAN 20 (`10.20.0.40/16`) |

**Accès ↔ Distribution (2960-24TT ↔ 3650-24PS en croisé redondant)**

| Équipement A | Interface A | Câble | Interface B | Équipement B | Mode / VLANs |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ASW1 | Gig0/1 | Croisé | Gig1/0/1 | DSW1 | Trunk 802.1Q (VLAN 10, 20) |
| ASW1 | Gig0/2 | Croisé | Gig1/0/1 | DSW2 | Trunk 802.1Q (VLAN 10, 20) |
| ASW2 | Gig0/1 | Croisé | Gig1/0/2 | DSW1 | Trunk 802.1Q (VLAN 10, 20) |
| ASW2 | Gig0/2 | Croisé | Gig1/0/2 | DSW2 | Trunk 802.1Q (VLAN 10, 20) |

**Distribution ↔ Cœur**

| Équipement A | Interface A | Câble | Interface B | Équipement B | Sous-réseau /30 (`no switchport`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DSW1 | Gig1/0/23 | Croisé | Gig1/0/1 | CSW1 | `10.0.1.0/30` (.2 ↔ .1) |
| DSW1 | Gig1/0/24 | Croisé | Gig1/0/1 | CSW2 | `10.0.2.0/30` (.2 ↔ .1) |
| DSW2 | Gig1/0/23 | Croisé | Gig1/0/2 | CSW1 | `10.0.3.0/30` (.2 ↔ .1) |
| DSW2 | Gig1/0/24 | Croisé | Gig1/0/2 | CSW2 | `10.0.4.0/30` (.2 ↔ .1) |

**Cœur ↔ Routeur Internet (2911) ↔ Serveur Web (Server-PT)**

| Équipement A | Interface A | Câble | Interface B | Équipement B | Sous-réseau / Rôle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CSW1 | Gig1/0/10 | Croisé | Gig1/0/10 | CSW2 | `10.0.9.0/30` (.1 ↔ .2) |
| CSW1 | Gig1/0/20 | Droit | Gig0/2 | Internet Router | `10.0.0.0/30` (.2 ↔ .1) — `nat inside` |
| CSW2 | Gig1/0/20 | Droit | Gig0/1 | Internet Router | `10.0.0.4/30` (.6 ↔ .5) — `nat inside` |
| Internet Router | Gig0/0 | Croisé | Fa0 | Server-PT Web | `203.0.113.0/24` (.1 ↔ .10) — `nat outside` |

Pour réaliser uniquement la moitié du TP1 (Bâtiment A) tout en validant la redondance HSRP, OSPF, le NAT et la QoS vers Internet :
* **Équipements à supprimer :** tout le Bâtiment B (`PC5` à `PC8`, `ASW3`, `ASW4`, `DSW3`, `DSW4`) ainsi que les VLAN 50 et VLAN 60.
* **Équipements à câbler et configurer :** `PC1` à `PC4`, `ASW1` et `ASW2` (VLAN 10 et 20), `DSW1` et `DSW2` (HSRP groupes 10 et 20), `CSW1` et `CSW2` (uniquement ports `Gig1/0/1`, `Gig1/0/2`, `Gig1/0/10` et `Gig1/0/20`), `Internet-Router` et `Server-PT Web`.

### 1.6. Intégration de la QoS sur la topologie 1 Bâtiment

Sur cette architecture, le goulot d'étranglement vers l'extérieur se situe sur l'interface WAN (`Gig0/0`) de `Internet-Router`. Selon la consigne de l'examen (prioriser le VLAN 10 par rapport au VLAN 20, ou prioriser un protocole comme HTTP), appliquer le modèle MQC en deux étapes :
* **Étape A — Classification et Marquage (au plus près de la source) :** sur `DSW1` et `DSW2` (en entrée des interfaces `vlan 10` ou des ports d'accès) ou en entrée des interfaces internes de `Internet-Router` (`Gig0/1` et `Gig0/2`).
* **Étape B — Ordonnancement / Réservation (sur le lien de congestion) :** en sortie de `Internet-Router` sur `Gig0/0` (vers le serveur Web) avec `priority percent` (file stricte LLQ) ou `bandwidth percent` (garantie CBWFQ).

```cisco
! --- Scénario type CTP : Prioriser le VLAN 10 (10.10.0.0/16) avec IPP 5 (ou DSCP EF/AF31) ---
! 1) Marquage en entrée (sur DSW1/DSW2 en int vlan 10, ou sur Internet-Router en Gig0/1 et Gig0/2)
access-list 10 permit 10.10.0.0 0.0.255.255
! (Variante par protocole HTTP : ip access-list extended ACL_HTTP -> permit tcp any any eq 80)

class-map match-all MATCH_VLAN10
 match access-group 10
exit

policy-map MARK_VLAN10
 class MATCH_VLAN10
  set precedence 5
  ! (Ou variante DSCP : set dscp af31)
 exit
exit

! Application en entrée (ex. sur Internet-Router vers CSW1 et CSW2) :
interface GigabitEthernet0/1
 service-policy input MARK_VLAN10
interface GigabitEthernet0/2
 service-policy input MARK_VLAN10
exit

! 2) Réservation de 20% de bande passante en sortie vers Internet (Internet-Router Gig0/0)
class-map match-all PRIO_IPP5
 match precedence 5
 ! (Ou si marquage DSCP : match dscp af31)
exit

policy-map QOS_WAN_OUT
 class PRIO_IPP5
  priority percent 20
  ! (Ou bandwidth percent 20 selon l'énoncé)
 exit
exit

interface GigabitEthernet0/0
 service-policy output QOS_WAN_OUT
exit
```

**Checklist de validation avant appel examinateur :**
1. `show standby brief` sur DSW1/DSW2 (Active/Standby inversés).
2. `show ip ospf neighbor` (tous les voisins en état `FULL`).
3. `show ip route ospf` (présence de `O*E2 0.0.0.0/0`).
4. `ping 10.20.0.20` et accès `http://203.0.113.10` depuis PC1 (y compris après coupure de DSW1).
5. `show policy-map interface gig0/0` après un ping/accès Web depuis PC1 (VLAN 10) pour vérifier l'incrémentation des paquets matchés et le champ ToS `0xA0` en mode Simulation.

#### Priorisation globale du Bâtiment A face à un futur Bâtiment B

Sur la topologie TP1 – Bâtiment A uniquement, le point de congestion se situe sur le lien WAN en sortie de `Internet-Router` (`GigabitEthernet0/0`) vers `Server-PT Web`. L'application de la QoS suit le modèle MQC (Modular QoS CLI) en deux temps : classification et marquage en entrée (sur `Gig0/1` et `Gig0/2` côté LAN/Cœur) puis ordonnancement et réservation en sortie (sur `Gig0/0` côté WAN).

Pour que l'ensemble du Bâtiment A soit prioritaire dès qu'un second bâtiment (Bâtiment B avec les VLAN 50 en `10.50.0.0/16` et VLAN 60 en `10.60.0.0/16`) sera raccordé à CSW1/CSW2, il faut marquer tous les sous-réseaux du Bâtiment A (VLAN 10 et VLAN 20). Le futur Bâtiment B n'étant pas inclus dans l'ACL de marquage, son trafic restera par défaut en IPP 0 (`class-default` / Best Effort) et cédera automatiquement la bande passante au Bâtiment A en cas de saturation sur `Gig0/0`.

```cisco
enable
configure terminal
! 1. Classifier tout le trafic provenant du Bâtiment A (VLAN 10 + VLAN 20)
ip access-list standard ACL_BATIMENT_A
 permit 10.10.0.0 0.0.255.255
 permit 10.20.0.0 0.0.255.255
exit

class-map match-all CM_BAT_A
 match access-group name ACL_BATIMENT_A
exit

! 2. Marquer les paquets du Bâtiment A avec IP Precedence 5 (ToS 0xA0)
policy-map PM_MARK_BAT_A
 class CM_BAT_A
  set precedence 5
 exit
exit

! Appliquer le marquage en entrée sur les deux liens venant de CSW1 et CSW2
interface GigabitEthernet0/1
 service-policy input PM_MARK_BAT_A
interface GigabitEthernet0/2
 service-policy input PM_MARK_BAT_A
exit

! 3. Réserver la bande passante en sortie WAN (Gig0/0) pour le trafic marqué IPP 5
class-map match-all CM_PRIO_BAT_A
 match precedence 5
exit

policy-map PM_WAN_OUT
 class CM_PRIO_BAT_A
  bandwidth percent 50
 exit
 class class-default
  fair-queue
 exit
exit

interface GigabitEthernet0/0
 service-policy output PM_WAN_OUT
exit
end
write memory
```

> **Évolution lors de l'ajout du Bâtiment B :** aucune modification n'est requise sur `Internet-Router` pour la QoS. Les paquets issus de `10.50.0.0/16` et `10.60.0.0/16` entreront sans marquage (`precedence 0`), tomberont dans `class-default` et passeront après le Bâtiment A en cas de congestion.

#### Comparatif des 2 mises en place de QoS (VLAN 10 vs Protocole)

Dans le cadre du TP1 (et du CTP), deux approches de classification et d'ordonnancement sont mises en œuvre selon la consigne :

**Mise en place 1 — Priorisation du VLAN 10 :**
* **Objectif :** privilégier un groupe d'utilisateurs/sous-réseau (VLAN 10) par rapport au VLAN 20.
* **Critère de classification :** ACL Standard sur l'adresse IP source (`10.10.0.0 0.0.255.255`).
* **Marquage utilisé :** IP Precedence (`set precedence 5`) — 3 bits de poids fort du champ ToS (`0xA0`).
* **Mécanisme de sortie :** LLQ (`priority percent 20`) — file à priorité stricte (faible latence, plafonnée à 20 % en congestion).

**Mise en place 2 (Autre) — Priorisation par protocole (ex. HTTP/Web) :**
* **Objectif :** privilégier un type d'application critique (flux Web TCP 80) quel que soit le VLAN source.
* **Critère de classification :** ACL Étendue sur le protocole et le port destination (`permit tcp any any eq 80`).
* **Marquage utilisé :** DSCP (`set dscp af31`) — 6 bits du champ DiffServ pour une granularité applicative (ToS `0x68`).
* **Mécanisme de sortie :** CBWFQ (`bandwidth percent 30`) — garantie minimale de bande passante sans priorité stricte.

```cisco
! === Configuration de la Mise en place 1 : Priorisation stricte du VLAN 10 (LLQ + IPP 5) ===
! --- Classification & Marquage en entrée (Gig0/1 et Gig0/2) ---
access-list 10 permit 10.10.0.0 0.0.255.255
class-map match-all MATCH_VLAN10
 match access-group 10
exit

policy-map MARK_VLAN10
 class MATCH_VLAN10
  set precedence 5
 exit
exit

interface range GigabitEthernet0/1 - 2
 service-policy input MARK_VLAN10
exit

! --- Ordonnancement LLQ en sortie (Gig0/0) ---
class-map match-all PRIO_IPP5
 match precedence 5
exit

policy-map QOS_WAN_VLAN10
 class PRIO_IPP5
  priority percent 20
 exit
exit

interface GigabitEthernet0/0
 service-policy output QOS_WAN_VLAN10
exit
```

```cisco
! === Configuration de la Mise en place 2 (Autre) : Priorisation du flux HTTP (CBWFQ + DSCP AF31) ===
! (Remplace les service-policy précédentes car une interface n'accepte qu'une seule policy-map par sens.)
! --- Classification applicative & Marquage DSCP en entrée (Gig0/1 et Gig0/2) ---
ip access-list extended ACL_HTTP
 permit tcp any any eq 80
exit

class-map match-all CLASS_HTTP
 match access-group name ACL_HTTP
exit

policy-map MARK_HTTP
 class CLASS_HTTP
  set dscp af31
 exit
exit

interface range GigabitEthernet0/1 - 2
 service-policy input MARK_HTTP
exit

! --- Garantie de bande passante CBWFQ en sortie (Gig0/0) ---
class-map match-all MATCH_AF31
 match dscp af31
exit

policy-map QOS_WAN_HTTP
 class MATCH_AF31
  bandwidth percent 30
 exit
exit

interface GigabitEthernet0/0
 service-policy output QOS_WAN_HTTP
exit
```

**Commandes de vérification QoS (CTP) :**
* `show policy-map interface GigabitEthernet0/1` (et `0/2`) : vérifie que les paquets entrants sont bien classifiés et marqués (`packets matched` en hausse).
* `show policy-map interface GigabitEthernet0/0` : vérifie la mise en file d'attente en sortie WAN après un ping ou une requête HTTP depuis PC1.
* **Mode Simulation Packet Tracer :** inspecter l'en-tête IP sortant vers `203.0.113.10` pour confirmer la modification du champ ToS (`0xA0` pour IPP 5, ou `0x68` pour DSCP AF31).

---

## PARTIE 2 — TP2 Réseaux : Qualité de Service (QoS), OSPF et NAT

### 2.1. Plan d'adressage et topologie multi-routeurs

**Règle de nommage du TP :** entre deux routeurs `Rx` et `Ry` (avec `x < y`), le réseau est `10.xy.0.0/16` et l'interface de chaque routeur porte l'octet hôte `.x`.

| Équipement | Interfaces & Adresses IP | Passerelle / Configuration spécifique |
| :--- | :--- | :--- |
| **PC1 (Bât. A)** | Fa0 : `10.1.0.101/16` | Passerelle : `10.1.0.1` (R1 Gig0/1) |
| **R1 (Bât. A)** | Gig0/1 : `10.1.0.1/16` \| Gig0/0 : `10.12.0.1/16` | OSPF Area 0 sur `10.1.0.0` et `10.12.0.0` |
| **R2 (Cœur)** | Gig0/1 : `10.12.0.2/16` \| Gig0/0 : `10.23.0.2/16` \| Gig0/2 : `10.25.0.2/16` | OSPF Area 0 sur les 3 réseaux (ou `10.0.0.0 0.255.255.255`) |
| **R3 (Bât. B)** | Gig0/1 : `10.23.0.3/16` \| Gig0/0 : `10.34.0.3/16` | OSPF Area 0 sur `10.23.0.0` et `10.34.0.0` |
| **PC2, PC3, PC4** | `10.34.0.102`, `.103`, `.104/16` | Passerelle : `10.34.0.3` (R3 Gig0/0) |
| **R4 (WRT300N)** | WAN : `10.34.0.4/16` (GW `10.34.0.3`) \| LAN : `10.4.0.1/16` | GUI : SSID `R4`, WPA2-PSK (AES), serveur DHCP `10.4.0.x` (NAT actif par défaut) |
| **R5 (Passerelle)** | Gig0/0 : `10.25.0.5/16` \| Gig0/1 (WAN) : `174.34.80.5/24` | OSPF Area 0 uniquement sur `10.25.0.0/16` |
| **Serveurs** | Interne : `10.25.0.100/16` (GW `10.25.0.5`) | Web Distant : `174.34.80.100/24` (GW `174.34.80.5`) |

### 2.2. Question de cours : Pourquoi Laptop0 pingue le serveur distant / R3 mais pas l'inverse ?

Le routeur Wi-Fi **R4** effectue du **NAT Overload (PAT)** dynamique entre son réseau privé `10.4.0.0/16` et son interface externe `10.34.0.4` :
1. **Sens sortant (Laptop0 → Extérieur) :** R4 crée une entrée dynamique dans sa table de translation associant l'IP privée et l'identifiant ICMP du portable à `10.34.0.4`. Lorsque l'Echo Reply revient vers `10.34.0.4`, R4 retrouve la session ouverte et remet le paquet à Laptop0.
2. **Sens entrant (Serveur distant ou R3 → Laptop0) :** l'émetteur vise directement l'adresse privée `10.4.0.x`. D'une part, R4 n'annonce pas `10.4.0.0/16` dans OSPF (R3 n'a donc aucune route vers ce réseau) ; d'autre part, même si le paquet atteignait R4, aucune session n'existe dans la table NAT et aucune règle de Port Forwarding n'est définie : R4 rejette donc le paquet.

### 2.3. Mise en œuvre de la QoS (Modèle DiffServ & MQC)

* **Principe fondamental :** on effectue la classification et le marquage au plus près de la source (en entrée sur **R2**), puis l'ordonnancement (scheduling) sur le lien de sortie sujet à congestion (en sortie sur **R5** vers Internet).
* **IPP vs DSCP :** `set precedence` utilise les 3 bits de poids fort du champ ToS (valeurs `0` à `7`). Un IPP `5` donne le motif binaire `10100000` (soit `0xA0` en hexadécimal, équivalent à DSCP 40 / CS5). Le DSCP utilise 6 bits (`0` à `63`) pour une granularité plus fine (`EF` = 46 pour la voix, `AF31` = 26 pour les flux critiques).
* **`priority percent` vs `bandwidth percent` :** `priority percent 20` crée une file à priorité stricte (**LLQ** — Low Latency Queuing) plafonnée à 20 % en cas de congestion (idéale pour la voix/temps réel). La variante `bandwidth percent 30` garantit une part minimale de bande passante sans priorité stricte (**CBWFQ**).

```cisco
! === ÉTAPE 1 : Marquage IPP 5 du Bâtiment A en entrée de R2 ===
enable
configure terminal
! Couvre tout le réseau du Bâtiment A (variante énoncé pour R1 seul : permit 10.12.0.1)
access-list 1 permit 10.1.0.0 0.0.255.255
class-map match-all MATCHA
 match access-group 1
exit
policy-map SETA
 class MATCHA
  set precedence 5
 exit
exit
interface GigabitEthernet0/1
 service-policy input SETA
exit

! === ÉTAPE 2 : Réservation LLQ 20% en sortie de R5 vers Internet ===
enable
configure terminal
class-map match-all MATCH5
 match precedence 5
exit
policy-map SETAPRIORITY20
 class MATCH5
  priority percent 20
 exit
exit
interface GigabitEthernet0/1
 service-policy output SETAPRIORITY20
exit

! === ÉTAPE 3 : Opération complémentaire — Classification HTTP par DSCP AF31 ===
! Sur R2 :
ip access-list extended ACL_HTTP
 permit tcp any any eq 80
exit
class-map match-all CLASS_HTTP
 match access-group name ACL_HTTP
exit
policy-map MARK_HTTP
 class CLASS_HTTP
  set dscp af31
 exit
exit
interface GigabitEthernet0/1
 service-policy input MARK_HTTP
exit

! Sur R5 (remplace la policy-map précédente sur Gig0/1 car une seule policy output est admise) :
class-map match-all MATCH_AF31
 match dscp af31
exit
policy-map BW_WEB
 class MATCH_AF31
  bandwidth percent 30
 exit
exit
```

---

## PARTIE 3 — TP1 Sans Fil : Wi-Fi Autonome (Routeur Cisco C887VAW)

### 3.1. Architecture interne et réinitialisation complète

Le **Cisco C887VAW** intègre deux systèmes IOS distincts dans le même boîtier : un routeur (ports `FastEthernet0-3`, `Vlan1`, routage, NAT, DHCP) et un point d'accès Wi-Fi (`Dot11Radio0`, interface pontée `BVI1`), reliés en interne par le lien `Wlan-GigabitEthernet0` / `GigabitEthernet0` et administrables via la console virtuelle `wlan-ap0`.

```cisco
! --- 1. Remise à zéro complète (Routeur + Module AP interne + VLANs) ---
enable
service-module wlan-ap 0 reset default-config
delete flash:vlan.dat
write erase
reload
! (Répondre "no" à la sauvegarde et "no" à l'assistant initial configuration dialog)
```

### 3.2. Configuration de base du routeur, accès Web, SSH et DHCP local

* **Réponse à la question de cours (rôle de l'interface Web) :** l'interface graphique permet de configurer le routeur (interfaces LAN/WAN, NAT, sécurité, Wi-Fi), de superviser en temps réel l'état des liens et des clients associés, et d'utiliser des assistants de déploiement rapide.
* **Dépannage Firefox (erreur 404 Not Found) :** un navigateur en français redirige vers `ccpExpress_fr.html` (absent de la Flash). Supprimer `_fr` dans l'URL : `http://192.168.1.1/flash:ccpexp/html/ccpExpress.html` (ou utiliser l'interface IOS native `http://192.168.1.1/level/15/exec/-`).

```cisco
enable
configure terminal
hostname R-C887VAW
no ip domain-lookup
username c887_admin privilege 15 secret Progtr00

! Activation Web HTTP / HTTPS
ip http server
ip http secure-server
ip http authentication local

! Optionnel : activation SSH v2 sur les lignes VTY
ip domain-name entreprise.local
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input telnet ssh
exit

! Interfaces internes : LAN (Vlan1), console AP (wlan-ap0) et lien interne AP
interface Vlan1
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
 no shutdown
exit

interface wlan-ap0
 ip address 172.16.1.1 255.255.255.0
 ! (Variante possible : ip unnumbered Vlan1)
 no shutdown
exit

interface Wlan-GigabitEthernet0
 switchport mode access
 switchport access vlan 1
 no shutdown
exit

interface range FastEthernet0 - 2
 switchport mode access
 switchport access vlan 1
 no shutdown
exit

! Serveur DHCP local pour les clients filaires et Wi-Fi
service dhcp
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp pool POOL_WIFI
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 10.0.0.1 8.8.8.8
exit
end
write memory
```

### 3.3. Bascule vers le point d'accès intégré (AP-C887VAW) et sécurité Wi-Fi

Depuis le mode privilégié du routeur, ouvrir la console interne : `service-module wlan-ap 0 session` (mot de passe enable par défaut : `Cisco`). Pour revenir au routeur à tout moment : `[Ctrl + Maj + 6]` puis `[x]`, puis `disconnect`.

```cisco
ap> enable
Password: Cisco
ap# configure terminal
hostname AP-C887VAW
no ip domain-lookup
username c887_admin privilege 15 secret Progtr00

! Interface de gestion pontée BVI1 et accès Web de l'AP
interface BVI1
 ip address 192.168.1.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.1.1
ip http server
ip http secure-server
ip http authentication local

! Création du SSID en WPA2-PSK (AES-CCMP)
dot11 ssid WIFI_R301
 vlan 1
 authentication open
 authentication key-management wpa version 2
 wpa-psk ascii 0 MotDePasseWifi2026
 guest-mode
exit

! Filtrage par adresse MAC (Liste blanche — désactiver "Adresse MAC aléatoire" sur mobile)
access-list 700 permit aaaa.bbbb.cccc 0000.0000.0000
access-list 700 deny 0000.0000.0000 ffff.ffff.ffff
dot11 association mac-list 700

! Radio 2.4 GHz (canaux sans chevauchement : 1, 6 ou 11)
interface Dot11Radio0
 no shutdown
 channel 6
 encryption vlan 1 mode ciphers aes-ccm
 ssid WIFI_R301
exit

! Pontage interne (Bridge-Group 1) indispensable entre la radio et le routeur
interface Dot11Radio0.1
 encapsulation dot1Q 1 native
 bridge-group 1
exit
interface GigabitEthernet0
 no shutdown
interface GigabitEthernet0.1
 encapsulation dot1Q 1 native
 bridge-group 1
exit
end
write memory
```

> **Option avancée (WPA2-Enterprise / RADIUS) :** activer `aaa new-model`, déclarer le serveur RADIUS (`radius-server host <IP> auth-port 1812 key <Secret>`), créer le groupe `RAD_GROUP` et la liste `aaa authentication login EAP_LIST group RAD_GROUP`, puis remplacer `wpa-psk` dans le SSID par `authentication open eap EAP_LIST` et `authentication network-eap EAP_LIST`.

### 3.4. Connexion au réseau de l'IUT (VLAN 800) et capture Wireshark (802.11)

**Raccordement IUT (VLAN 800) :**
* **Cas A (Pontage direct) :** relier la prise murale IUT à un port du VLAN 1 et passer `Vlan1` et `BVI1` en `ip address dhcp`.
* **Cas B (Routage NAT/PAT) :** isoler `FastEthernet3` dans le `vlan 800` (`switchport mode access` ou `trunk` selon le port amont), configurer `interface Vlan800` (`ip address dhcp` ou IP fixe ex. `10.0.0.2/24` + `ip route 0.0.0.0 0.0.0.0 10.0.0.1` + `ip name-server 10.0.0.1`) avec `ip nat outside`, et activer le NAT Overload (`ip nat inside source list 1 interface Vlan800 overload`).

**Mode Managed vs Mode Monitor (Wireshark) :** en mode normal (Managed), le pilote Wi-Fi convertit les trames radio en pseudo-trames Ethernet II (802.3) déchiffrées et masque les trames de gestion. En passant le dongle USB en mode Monitor, Wireshark capture les véritables trames IEEE 802.11 (précédées d'un en-tête Radiotap) de tout le canal : trames de gestion (`wlan.fc.type == 0`), trames de contrôle (`wlan.fc.type == 1`) et trames de données chiffrées (`wlan.fc.type == 2`).

```bash
# Passage du dongle Wi-Fi en mode Monitor sur le canal de la borne (ex. canal 6)
sudo systemctl stop NetworkManager
sudo airmon-ng check kill
sudo ifconfig usb-wan0 down
sudo iwconfig usb-wan0 mode monitor
sudo iwconfig usb-wan0 channel 6
sudo ifconfig usb-wan0 up
```

| Phase de connexion 802.11 | Trames observées dans Wireshark | Rôle dans l'établissement du lien |
| :--- | :--- | :--- |
| **1. Découverte active** | `Probe Request` → `Probe Response` | Le mobile recherche le SSID ; l'AP répond avec ses débits et paramètres. |
| **2. Authentification 802.11** | `Authentication` (Seq 1 → Seq 2) | Authentification préalable en système ouvert (Open System). |
| **3. Association** | `Association Request` → `Response` | Négociation des capacités WPA2/AES et attribution d'un identifiant AID. |
| **4. 4-Way Handshake WPA2** | 4 trames `EAPOL-Key` (Messages 1 à 4) | Échange des nombres aléatoires (ANonce/SNonce) et dérivation des clés PTK/GTK. |
| **5. Trafic utilisateur** | `QoS Data` (flag `Protected = 1`) | Trames DHCP, ARP et IP chiffrées par AES-CCMP. |

---

## PARTIE 4 — TP2 Sans Fil : Wi-Fi Centralisé (Cisco WLC 2504 & Bornes Légères)

### 4.1. Plan d'adressage Labo R301 et procédure critique de Downgrade Firmware

Dans une architecture centralisée, les bornes légères (LAP) n'ont aucune configuration locale : elles reçoivent une IP via DHCP, localisent le contrôleur WLC via l'**Option 43** et montent un tunnel chiffré **CAPWAP / DTLS**.

| Équipement / Rôle | Adresse IP / Masque | Paramètres de référence |
| :--- | :--- | :--- |
| **Passerelle (RT-Box)** | `192.31.25.1 / 24` | Carte WAN en NAT, carte LAN en mode Pont (Bridge) |
| **Serveur DHCP (Xubuntu)** | `192.31.25.2 / 24` | Étendue `.100–.200` + Option 43 + DNS IUT (`172.18.26.101`) |
| **Contrôleur Cisco 2504** | `192.31.25.250 / 24` | Interface Management (Port physique 1, VLAN 0 untagged) |
| **Virtual Gateway (WLC)** | `192.0.2.1` | IP fictive non routable pour le relais DHCP et la mobilité |

> **Piège matériel IUT — Version Firmware du WLC 2504 :** Les bornes légères du labo ne s'attachent pas si le contrôleur tourne sous **AireOS 8.5.x.x**. Vérifier la version via `show sysinfo` et `show boot`. Si le WLC est en 8.5 : taper `reset system`, puis appuyer en rafale sur la touche **Échap** dès le défilement du démarrage pour afficher le *Boot Loader Menu* et choisir l'option `2. Run backup image (8.0.115.0)`.

### 4.2. Réinitialisation et assistant CLI du Cisco 2504 (9600 bauds, 8N1)

Au démarrage du contrôleur, saisir `Recover-config` (ou en CLI sur un WLC déjà démarré : `clear config` puis `reset system`), puis renseigner l'assistant initial :
* **Terminate autoinstall? :** `yes` | **System Name :** `WLC` | **Admin User / Password :** `admin` / `Progtr00`
* **Enable LAG? :** `no` | **Management IP / Netmask / Gateway :** `192.31.25.250` / `255.255.255.0` / `192.31.25.1`
* **VLAN ID :** `0` | **Port Num :** `1` | **DHCP Server IP :** `192.31.25.2` | **Virtual Gateway IP :** `192.0.2.1`
* **Multicast IP :** `239.1.1.1` | **Mobility Group :** `R301` | **SSID initial :** `WIFI-INIT` | **DHCP Bridging :** `no`
* **Country Code :** `fr` | **802.11b / a / g / Auto-RF :** `yes` | **Configure time now :** `yes` (format `MM/DD/YY` et `HH:MM:SS`).

### 4.3. Serveur DHCP Linux et calcul de l'Option 43 Cisco

L'Option 43 transmet l'adresse IP du contrôleur en hexadécimal sous la forme `f1:04:XX:XX:XX:XX` (`f1` = type WLC IP, `04` = longueur 4 octets).  
Exemple pour `192.31.25.250` : `192` = `c0`, `31` = `1f`, `25` = `19`, `250` = `fa` → `f1:04:c0:1f:19:fa` (sur un routeur Cisco IOS : `option 43 hex f104.c01f.19fa`).

```bash
# 1. Installer isc-dhcp-server (en NAT temporaire), puis repasser la carte VM en Bridge
# 2. Dans /etc/default/isc-dhcp-server : INTERFACESv4="enp0s3" (vérifier le nom via ip a)
# 3. Dans /etc/dhcp/dhcpd.conf :
subnet 192.31.25.0 netmask 255.255.255.0 {
  range 192.31.25.100 192.31.25.200;
  option subnet-mask 255.255.255.0;
  option routers 192.31.25.1;
  option domain-name-servers 172.18.26.101, 172.18.26.102, 172.18.50.101;
  option vendor-encapsulated-options f1:04:c0:1f:19:fa;
}
# 4. Tester et relancer : sudo dhcpd -t && sudo systemctl restart isc-dhcp-server
```

### 4.4. Horloge, autorisation de la borne (JOIN CAPWAP) et création des WLAN

**Séquence d'attachement (JOIN) :**
1. La borne obtient une IP et l'Option 43 par DHCP.
2. Envoi d'un `Discovery Request` au WLC et réception du `Discovery Response`.
3. Établissement du tunnel chiffré **DTLS** (vérification des certificats X.509, d'où l'importance critique d'une horloge à jour).
4. Échange `Join Request` / `Join Response` et téléchargement de la configuration.

**Via l'interface Web (`https://192.31.25.250`) :**
* **Horloge :** menu `Commands` → `Set Time`.
* **Autorisation MAC de la borne :** `Security` → `AAA` → `AP Policies` → `Add` (saisir la MAC Ethernet de la borne, type `MIC/SSC`).
* **WLAN Ouvert :** `WLANs` → `Create New` → onglet `General` (`Status: Enabled`, `Interface: management`), onglet `Security` → `Layer 2` (`Layer 2 Security: None`).
* **WLAN Sécurisé WPA2-PSK :** même création, puis dans `Security` → `Layer 2` : choisir `WPA+WPA2`, cocher `WPA2 Policy` + `AES`, cocher `PSK` (format `ASCII`, clé 8 à 63 caractères), puis cliquer sur `Apply` et `Save Configuration`.
* **Options avancées :** filtrage Web uniquement via `Security` → `Access Control Lists` (autoriser TCP 80/443 et UDP 53) ; profils QoS dans `WLANs` → `[WLAN]` → `QoS` (`Platinum` = voix, `Gold` = vidéo, `Silver` = défaut, `Bronze` = arrière-plan) ; authentification 802.1X via `Security` → `AAA` → `RADIUS` → `Authentication` → `New`.

```cisco
! --- Équivalent CLI complet sur le contrôleur Cisco 2504 ---
config time manual 11/23/26 10:30:00
config auth-list add mic AA:BB:CC:DD:EE:FF
config auth-list ap-policy authorize-ap enable

! WLAN 1 : Ouvert
config wlan create 1 WIFI-OUVERT WIFI-OUVERT
config wlan interface 1 management
config wlan broadcast-ssid enable 1
config wlan security wpa disable 1
config wlan enable 1

! WLAN 2 : Sécurisé WPA2-PSK (AES) — toujours désactiver le WLAN avant modification
config wlan create 2 WIFI-SECURISE WIFI-SECURISE
config wlan interface 2 management
config wlan broadcast-ssid enable 2
config wlan disable 2
config wlan security wpa enable 2
config wlan security wpa wpa2 enable 2
config wlan security wpa wpa2 ciphers aes enable 2
config wlan security wpa akm 802.1X disable 2
config wlan security wpa akm psk enable 2
config wlan security wpa akm psk set-key ascii SecretWifi2026 2
config wlan enable 2
save config
```

> **Test client :** vérifier sur le smartphone la réception IP DHCP, la passerelle, les serveurs DNS et, si le réseau de l'IUT l'exige, la configuration du proxy HTTP avant d'ouvrir une page Web.

---

## PARTIE 5 — Mémo Express : Commandes de Vérification pour le CTP

| Domaine / TP | Commandes de diagnostic et validation | Résultat attendu |
| :--- | :--- | :--- |
| **VLAN & Trunks (TP1)** | `show vlan brief` \| `show interfaces trunk` | Ports d'accès dans le bon VLAN ; liens montants en mode trunk (802.1Q). |
| **Redondance HSRP (TP1)** | `show standby brief` \| `show standby` | Un DSW en état `Active` (prio 105), l'autre en `Standby` (prio 95). |
| **Routage OSPF (TP1 & TP2)** | `show ip ospf neighbor` \| `show ip route ospf` | Adjacences à l'état `FULL` ; route par défaut `O*E2 0.0.0.0/0` propagée. |
| **NAT & DHCP (TP1, TP2, Wi-Fi)** | `show ip nat translations` \| `show ip dhcp binding` | Sessions traduites actives (Inside global/local) et baux IP attribués. |
| **Qualité de Service (TP2)** | `show policy-map interface gig0/1` \| `show access-lists` | Compteurs `packets matched` qui s'incrémentent ; ToS `0xA0` en simulation. |
| **Wi-Fi Autonome (C887VAW)** | `show ip interface brief` \| `show dot11 associations` | `Vlan1`, `Vlan800`, `BVI1` et `Dot11Radio0` en `up/up` ; clients en état `Assoc`. |
| **Wi-Fi Centralisé (WLC 2504)** | `show sysinfo` \| `show ap summary` \| `show wlan summary` \| `show client summary` | Version `8.0.115.0` ; borne légère enregistrée (`Joined`) ; WLAN `Enabled` ; clients en état `RUN`. |
