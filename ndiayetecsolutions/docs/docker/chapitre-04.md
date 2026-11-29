
# Chapitre 04 — Gestion des réseaux Docker

## 1. Objectifs du chapitre

À la fin de ce chapitre, vous serez capable de :

- Comprendre le fonctionnement du réseau Docker.
- Identifier les différents types de réseaux.
- Lister et inspecter les réseaux Docker.
- Publier les ports des conteneurs.
- Créer des réseaux personnalisés.
- Faire communiquer plusieurs conteneurs.
- Comprendre la résolution DNS interne.
- Connecter et déconnecter des conteneurs.
- Isoler les communications réseau.
- Supprimer les réseaux inutilisés.

### Prérequis

- Docker Engine installé et fonctionnel.
- Connaissance des commandes Docker de base.
- Connaissance des images et des conteneurs.
- Notions fondamentales en réseau TCP/IP.

### Environnement de travail

| Élément | Valeur |
|---|---|
| Serveur | docker-lab |
| Système | Debian 13 |
| Moteur de conteneurisation | Docker Engine |



## 2. Comprendre le réseau Docker

Docker fournit des mécanismes réseau permettant
aux conteneurs de communiquer entre eux, avec
le serveur hôte et avec les réseaux externes.

### 2.1 Architecture réseau

```mermaid
flowchart TD
    A["Réseau local / Internet"]
    B["enp0s3 - 192.168.1.139/24"]
    C["docker0 - 172.17.0.1/16"]
    D["Paire veth"]
    E["Conteneur alpine-01 - eth0"]

    A <--> B
    B <-->|Routage / NAT| C
    C <--> D
    D <--> E

    classDef network fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef bridge fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B network
    class C,D bridge
    class E container
```

### 2.2 Interfaces réseau

| Interface | Description |
|---|---|
| `enp0s3` | Interface réseau principale du serveur. |
| `docker0` | Pont réseau virtuel Docker. |
| `veth` | Interface virtuelle reliant les espaces réseau. |
| `eth0` | Interface réseau du conteneur. |
| `lo` | Interface de bouclage locale. |

Une paire veth fonctionne comme un câble
Ethernet virtuel.



### 2.3 Observer le réseau depuis l'hôte

#### Identifier les interfaces réseau

```bash
ip -br addr
```

Résultat simplifié :

```text
lo               UNKNOWN  127.0.0.1/8
enp0s3           UP       192.168.1.139/24
docker0          UP       172.17.0.1/16
veth4538f88@if2  UP
```

**Interprétation :**

- `lo` : interface de bouclage permettant au serveur
  de communiquer avec lui-même.
- `enp0s3` : interface réseau principale du serveur,
  connectée au réseau local `192.168.1.0/24`.
- `docker0` : pont réseau virtuel créé par Docker,
  utilisant le sous-réseau `172.17.0.0/16`.
- `veth4538f88` : interface virtuelle reliant le
  conteneur au réseau Docker.

L'état `UP` indique que l'interface est activée.

#### Examiner le bridge Docker

```bash
ip addr show docker0
```

Extrait du résultat :

```text
docker0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    mtu 1500
    inet 172.17.0.1/16 brd 172.17.255.255
```

**Interprétation :**

| Information | Signification |
|---|---|
| `UP` | Interface activée administrativement. |
| `LOWER_UP` | Couche de liaison opérationnelle. |
| `mtu 1500` | Taille maximale d'un paquet IP de 1500 octets sur cette interface. |
| `172.17.0.1` | Adresse IP du bridge Docker. |
| `/16` | Masque réseau 255.255.0.0. |
| `172.17.255.255` | Adresse de broadcast du sous-réseau. |

L'adresse `172.17.0.1` sert de passerelle
aux conteneurs connectés à ce réseau.

#### Identifier les interfaces connectées au bridge

```bash
bridge link show
```

Extrait du résultat :

```text
17: veth4538f88@enp0s3:
    master docker0 state forwarding
```

**Interprétation :**

- `17` : index de l'interface côté hôte.
- `veth4538f88` : interface virtuelle du conteneur.
- `master docker0` : interface rattachée au bridge Docker.
- `state forwarding` : le port du bridge est autorisé
  à transmettre les trames Ethernet.

Cette sortie confirme que l'interface virtuelle
du conteneur est connectée au bridge `docker0`.

#### Examiner la table de routage de l'hôte

```bash
ip route
```

Résultat :

```text
default via 192.168.1.254 dev enp0s3 proto dhcp src 192.168.1.139 metric 1002
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1
192.168.1.0/24 dev enp0s3 proto dhcp scope link src 192.168.1.139 metric 1002
```

**Interprétation :**

| Destination | Interface | Rôle |
|---|---|---|
| `default` | enp0s3 | Accès aux réseaux distants via 192.168.1.254. |
| `172.17.0.0/16` | docker0 | Accès direct au réseau Docker. |
| `192.168.1.0/24` | enp0s3 | Accès direct au réseau local. |

Le serveur possède donc deux réseaux IPv4
directement connectés : le réseau local et
le réseau Docker.

La route par défaut est utilisée lorsqu'aucune
route plus spécifique ne correspond à la destination.

### 2.4 Observer le réseau depuis le conteneur

#### Identifier les interfaces du conteneur

```bash
docker exec alpine-01 ip addr
```

Extrait du résultat :

```text
1: lo:
    inet 127.0.0.1/8

2: eth0@if17:
    inet 172.17.0.5/16
```

**Interprétation :**

- `lo` : interface de bouclage propre au conteneur.
- `eth0` : interface réseau principale du conteneur.
- `172.17.0.5/16` : adresse IP privée attribuée par Docker.
- `@if17` : référence à l'index de l'interface
  située à l'autre extrémité de la paire veth.

L'index 17 correspond à l'interface
`veth4538f88` observée précédemment sur l'hôte.

```mermaid
flowchart TD
    A["Bridge docker0<br/>172.17.0.1/16"]
    B["veth4538f88<br/>Index 17 - Hôte"]
    C["eth0<br/>Index 2 - Conteneur"]
    D["alpine-01<br/>172.17.0.5/16"]

    A <--> B
    B <-->|Paire veth| C
    C <--> D

    classDef bridge fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B bridge
    class C,D container
```

!!! info "Network Namespace"
    Le conteneur possède son propre espace réseau
    (network namespace), avec ses interfaces,
    ses adresses IP et sa table de routage.

#### Examiner la table de routage du conteneur

```bash
docker exec alpine-01 ip route
```

Résultat :

```text
default via 172.17.0.1 dev eth0
172.17.0.0/16 dev eth0 scope link src 172.17.0.5
```

**Interprétation :**

- Les destinations appartenant au réseau
  `172.17.0.0/16` sont directement accessibles
  via `eth0`.
- Les autres destinations sont accessibles
  via la passerelle `172.17.0.1`.

Le bridge Docker constitue donc la passerelle
du conteneur vers les réseaux externes.

#### Comparaison entre l'hôte et le conteneur

| Information | Hôte | Conteneur |
|---|---|---|
| Interface principale | enp0s3 | eth0 |
| Adresse IP principale | 192.168.1.139 | 172.17.0.5 |
| Masque réseau | /24 | /16 |
| Passerelle | 192.168.1.254 | 172.17.0.1 |

### 2.5 Tester la connectivité réseau

#### Tester la communication avec la passerelle

```bash
docker exec alpine-01 ping -c 4 172.17.0.1
```

Extrait du résultat :

```text
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 0.065/0.104/0.180 ms
```

**Interprétation :**

Les quatre paquets ICMP envoyés ont reçu une réponse.

- Perte de paquets : 0 %.
- Latence moyenne : 0,104 ms.

Le conteneur peut communiquer avec sa passerelle
Docker. La liaison réseau entre le conteneur
et l'hôte est fonctionnelle.

#### Tester la connectivité Internet

```bash
docker exec alpine-01 ping -c 4 1.1.1.1
```

Extrait du résultat :

```text
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 9.324/10.257/11.116 ms
```

**Interprétation :**

Le conteneur parvient à joindre une adresse IP
publique sur Internet.

- Perte de paquets : 0 %.
- Latence moyenne : 10,257 ms.

Ce test valide la connectivité IP vers Internet,
indépendamment de la résolution DNS.

Dans la configuration bridge standard, Docker
utilise le NAT pour permettre aux conteneurs
d'accéder aux réseaux externes.

```mermaid
flowchart TD
    A["Conteneur<br/>172.17.0.5"]
    B["Passerelle Docker<br/>172.17.0.1"]
    C["Hôte - NAT<br/>192.168.1.139"]
    D["Routeur<br/>192.168.1.254"]
    E["Internet<br/>1.1.1.1"]

    A --> B
    B --> C
    C --> D
    D --> E

    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef gateway fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef network fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A container
    class B,C gateway
    class D,E network
```

!!! info "NAT - Network Address Translation"
    Dans une configuration bridge standard,
    l'adresse IP source privée du conteneur
    est remplacée par une adresse de l'hôte
    lors de la sortie vers un réseau externe.

#### Tester la résolution DNS

```bash
docker exec alpine-01 nslookup google.com
```

Résultat :

```text
Server:         192.168.1.254
Address:        192.168.1.254:53

Non-authoritative answer:
Name:   google.com
Address: 172.217.22.14

Non-authoritative answer:
Name:   google.com
Address: 2a00:1450:4007:81c::200e
```

**Interprétation :**

- `192.168.1.254` : serveur DNS interrogé.
- `53` : port utilisé par le service DNS.
- `172.217.22.14` : adresse IPv4 retournée.
- `2a00:1450:4007:81c::200e` : adresse IPv6 retournée.

La mention `Non-authoritative answer` signifie
que le serveur interrogé n'est pas le serveur
DNS faisant autorité pour ce domaine.

La résolution DNS fonctionne correctement.

!!! note
    La résolution d'une adresse IPv6 ne garantit
    pas que le conteneur dispose d'une connectivité
    IPv6 vers Internet.

#### Tester une requête HTTP

```bash
docker exec alpine-01 wget -qO- http://example.com
```

Extrait du résultat :

```html
<!doctype html>
<html lang=en>
<head>
<title>Example Domain</title>
```

**Interprétation :**

Le conteneur a réussi à récupérer le contenu
HTML d'un site externe.

Ce test confirme le fonctionnement de la
résolution DNS, de la connectivité réseau
et de la communication HTTP.

### 2.6 Bilan des tests réseau

| Test | Résultat | Validation |
|---|---|---|
| Interfaces réseau | Actives | OK |
| Connexion au bridge | Forwarding | OK |
| Routage du conteneur | Passerelle présente | OK |
| Ping passerelle | 0 % de perte | OK |
| Ping Internet | 0 % de perte | OK |
| Résolution DNS | Fonctionnelle | OK |
| Requête HTTP | Contenu HTML reçu | OK |

!!! success "Validation"
    Le conteneur dispose d'une connectivité
    réseau IPv4 fonctionnelle et peut accéder
    aux services externes.




## 3. Les différents types de réseaux Docker

Docker propose plusieurs pilotes réseau (network drivers)
permettant d'adapter la connectivité des conteneurs
aux besoins de l'infrastructure.

### 3.1 Les principaux pilotes réseau

#### Bridge

Le pilote bridge permet de connecter plusieurs
conteneurs à un pont réseau virtuel.

Chaque conteneur dispose de sa propre adresse IP
et de son propre espace réseau.

```mermaid
flowchart TD
    A["Réseau de l'hôte"]
    B["Bridge Docker"]
    C["Conteneur A"]
    D["Conteneur B"]

    A <--> B
    B <--> C
    B <--> D

    classDef network fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef bridge fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A network
    class B bridge
    class C,D container
```

**Cas d'utilisation :** applications web, bases
de données et communication entre conteneurs
sur un même serveur.

#### Host

Le conteneur partage directement l'espace réseau
du serveur hôte.

```mermaid
flowchart TD
    A["Réseau de l'hôte"]
    B["Conteneur"]

    A <--> B

    classDef network fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A network
    class B container
```

Le conteneur ne possède pas d'adresse IP réseau
distincte de celle de l'hôte.

**Cas d'utilisation :** applications nécessitant
un accès direct au réseau du serveur.

!!! warning "Isolation"
    Le mode host supprime l'isolation de l'espace
    réseau entre le conteneur et l'hôte.
    Les conflits de ports sont possibles.

#### None

Le conteneur ne dispose d'aucune connectivité
réseau externe par défaut.

Seule l'interface de bouclage `lo` est disponible.

**Cas d'utilisation :** traitements locaux,
calculs ou tâches ne nécessitant pas de réseau.

#### Overlay

Le pilote overlay permet de faire communiquer
des conteneurs répartis sur plusieurs hôtes Docker.

```mermaid
flowchart TD
    A["Réseau Overlay"]

    subgraph H1["Hôte Docker 1"]
        B["Conteneur A"]
    end

    subgraph H2["Hôte Docker 2"]
        C["Conteneur B"]
    end

    A <--> B
    A <--> C

    classDef network fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A network
    class B,C container
```

**Cas d'utilisation :** applications distribuées
et clusters Docker Swarm.

#### Macvlan

Le pilote macvlan permet notamment de connecter
les conteneurs directement au réseau local.

Chaque conteneur peut disposer de sa propre
adresse IP et de sa propre adresse MAC.

**Cas d'utilisation :** intégration de conteneurs
dans une infrastructure réseau existante.

#### IPvlan

Le pilote ipvlan permet d'attribuer des adresses IP
distinctes aux conteneurs tout en partageant
l'adresse MAC de l'interface parente.

**Cas d'utilisation :** infrastructures réseau
limitant le nombre d'adresses MAC autorisées.

### 3.2 Identifier les réseaux disponibles

```bash
docker network ls
```

Résultat :

```text
NETWORK ID     NAME      DRIVER    SCOPE
494aeb79d91a   bridge    bridge    local
cd9bc4d94c03   host      host      local
1cfad9fcdcf2   none      null      local
```

**Interprétation :**

| Colonne | Description |
|---|---|
| NETWORK ID | Identifiant unique du réseau. |
| NAME | Nom du réseau. |
| DRIVER | Pilote réseau utilisé. |
| SCOPE | Périmètre du réseau. |

Docker crée automatiquement trois réseaux :

- `bridge` : réseau par défaut des conteneurs.
- `host` : partage du réseau de l'hôte.
- `none` : absence de connectivité réseau externe.

La valeur `local` indique que le réseau est
géré à l'échelle de l'hôte Docker.

### 3.3 Identifier les pilotes installés

```bash
docker info --format '{{json .Plugins.Network}}'
```

Résultat attendu :

```json
["bridge","host","ipvlan","macvlan","null","overlay"]
```

Cette sortie présente les pilotes réseau disponibles
dans Docker Engine.

!!! note "Pilote et réseau"
    Un pilote disponible ne signifie pas
    qu'un réseau utilisant ce pilote existe déjà.

    Plusieurs réseaux peuvent utiliser le même pilote.

### 3.4 Comparaison des pilotes réseau

| Pilote | IP distincte | Cas d'utilisation |
|---|---|---|
| bridge | Oui | Applications sur un même hôte. |
| host | Non | Accès direct au réseau de l'hôte. |
| none | Non, hors loopback | Traitements sans réseau. |
| overlay | Oui | Applications distribuées. |
| macvlan | Oui | Intégration au réseau physique. |
| ipvlan | Oui | Intégration avec partage de l'adresse MAC. |

!!! tip "Bonne pratique"
    Privilégier les réseaux bridge personnalisés
    pour les applications classiques déployées
    sur un même serveur Docker.




## 4. Lister et inspecter les réseaux Docker

L'inspection des réseaux Docker permet d'analyser
leur configuration, leur adressage IP, leurs options
et les conteneurs qui y sont connectés.

### 4.1 Filtrer les réseaux Docker

#### Filtrer par pilote réseau

```bash
docker network ls --filter driver=bridge
```

Résultat :

```text
NETWORK ID     NAME      DRIVER    SCOPE
494aeb79d91a   bridge    bridge    local
```

Seuls les réseaux utilisant le pilote bridge
sont affichés.

#### Afficher les réseaux intégrés

```bash
docker network ls --filter type=builtin
```

Résultat :

```text
NETWORK ID     NAME      DRIVER    SCOPE
494aeb79d91a   bridge    bridge    local
cd9bc4d94c03   host      host      local
1cfad9fcdcf2   none      null      local
```

Ces trois réseaux sont créés automatiquement
par Docker.

#### Afficher les réseaux personnalisés

```bash
docker network ls --filter type=custom
```

Résultat :

```text
NETWORK ID   NAME      DRIVER    SCOPE
```

L'absence de résultat indique qu'aucun réseau
personnalisé n'a encore été créé.

#### Afficher uniquement les identifiants

```bash
docker network ls -q
```

Résultat :

```text
494aeb79d91a
cd9bc4d94c03
1cfad9fcdcf2
```

L'option `-q` (quiet) affiche uniquement les
identifiants des réseaux.

Elle est particulièrement utile dans les scripts
d'automatisation.

### 4.2 Inspecter un réseau Docker

```bash
docker network inspect bridge
```

Extrait du résultat :

```json
{
    "Name": "bridge",
    "Scope": "local",
    "Driver": "bridge",
    "EnableIPv4": true,
    "EnableIPv6": false,
    "Internal": false,
    "Attachable": false,
    "Ingress": false
}
```

**Interprétation :**

| Champ | Valeur | Signification |
|---|---|---|
| Name | bridge | Nom du réseau. |
| Scope | local | Réseau limité à l'hôte Docker. |
| Driver | bridge | Utilisation d'un pont réseau virtuel. |
| EnableIPv4 | true | Adressage IPv4 activé. |
| EnableIPv6 | false | Adressage IPv6 Docker désactivé. |
| Internal | false | Réseau non limité aux communications internes. |
| Attachable | false | Indicateur d'attachement manuel non activé. |
| Ingress | false | Réseau non dédié au routage ingress de Swarm. |

!!! note "Attachable"
    La valeur `false` n'empêche pas de connecter
    manuellement un conteneur autonome à un réseau
    bridge local. Cette option concerne notamment
    l'attachement de conteneurs aux réseaux Swarm.

### 4.3 Comprendre IPAM

IPAM (IP Address Management) est le mécanisme
de gestion des adresses IP utilisé par Docker.

Extrait de la configuration IPAM :

```json
"IPAM": {
    "Driver": "default",
    "Options": null,
    "Config": [
        {
            "Subnet": "172.17.0.0/16",
            "Gateway": "172.17.0.1"
        }
    ]
}
```

**Interprétation :**

- `Driver: default` : utilisation du gestionnaire
  d'adresses IP intégré à Docker.
- `Options: null` : aucune option IPAM spécifique.
- `Subnet` : sous-réseau utilisé pour attribuer
  les adresses IP aux conteneurs.
- `Gateway` : adresse de la passerelle du réseau.

#### Récupérer le sous-réseau

```bash
docker network inspect bridge --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
```

Résultat :

```text
172.17.0.0/16
```

Le préfixe `/16` correspond au masque
`255.255.0.0`.

#### Récupérer la passerelle

```bash
docker network inspect bridge --format '{{range .IPAM.Config}}{{.Gateway}}{{end}}'
```

Résultat :

```text
172.17.0.1
```

Cette adresse correspond à celle de l'interface
`docker0` observée précédemment sur l'hôte.

#### Capacité d'adressage du réseau

Un sous-réseau IPv4 en `/16` contient
65 536 adresses.

| Information | Valeur |
|---|---|
| Sous-réseau | 172.17.0.0/16 |
| Masque | 255.255.0.0 |
| Adresse réseau | 172.17.0.0 |
| Passerelle Docker | 172.17.0.1 |
| Première IP potentiellement attribuable à un conteneur | 172.17.0.2 |
| Dernière IP utilisable | 172.17.255.254 |
| Broadcast | 172.17.255.255 |

Docker réserve certaines adresses pour le
fonctionnement du réseau.

#### Consulter l'utilisation des adresses IP

Dans le résultat de l'inspection, nous retrouvons :

```json
"Status": {
    "IPAM": {
        "Subnets": {
            "172.17.0.0/16": {
                "IPsInUse": 4,
                "DynamicIPsAvailable": 65532
            }
        }
    }
}
```

**Interprétation :**

- `IPsInUse: 4` : quatre adresses sont comptabilisées
  comme utilisées ou réservées par IPAM.
- `DynamicIPsAvailable: 65532` : nombre d'adresses
  encore disponibles pour l'allocation dynamique.

Les quatre adresses comptabilisées correspondent
vraisemblablement à l'adresse réseau, à la passerelle,
à l'adresse de broadcast et à l'adresse du conteneur.

!!! note
    Le nombre d'adresses utilisées ne correspond
    pas nécessairement au nombre de conteneurs actifs.

### 4.4 Identifier les conteneurs connectés

```bash
docker network inspect bridge --format '{{json .Containers}}'
```

Extrait simplifié du résultat :

```json
{
    "Name": "alpine-01",
    "MacAddress": "7e:27:8a:a0:fb:5e",
    "IPv4Address": "172.17.0.5/16",
    "IPv6Address": ""
}
```

**Interprétation :**

- `Name` : nom du conteneur connecté.
- `MacAddress` : adresse MAC de son interface réseau.
- `IPv4Address` : adresse IPv4 attribuée au conteneur.
- `IPv6Address` : aucune adresse IPv6 attribuée
  par ce réseau Docker.

Pour obtenir un affichage plus lisible :

```bash
docker network inspect bridge --format '{{range .Containers}}{{.Name}} : {{.IPv4Address}}{{println}}{{end}}'
```

Résultat :

```text
alpine-01 : 172.17.0.5/16
```

Un seul conteneur est actuellement connecté
au réseau bridge.

#### Identifier les réseaux d'un conteneur

```bash
docker inspect alpine-01 --format '{{json .NetworkSettings.Networks}}'
```

Extrait simplifié :

```json
{
    "bridge": {
        "Gateway": "172.17.0.1",
        "IPAddress": "172.17.0.5",
        "MacAddress": "7e:27:8a:a0:fb:5e",
        "IPPrefixLen": 16,
        "DNSNames": null
    }
}
```

Cette inspection confirme que le conteneur
`alpine-01` appartient au réseau bridge.

Les adresses IP et MAC correspondent aux
informations observées avec la commande
`ip addr` dans le conteneur.

```mermaid
flowchart TD
    A["Réseau bridge<br/>172.17.0.0/16"]
    B["docker0<br/>172.17.0.1"]
    C["alpine-01<br/>172.17.0.5/16"]

    A --- B
    B <--> C

    classDef network fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef bridge fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A network
    class B bridge
    class C container
```

### 4.5 Examiner les options du réseau

```bash
docker network inspect bridge --format '{{json .Options}}'
```

Résultat :

```json
{
    "com.docker.network.bridge.default_bridge": "true",
    "com.docker.network.bridge.enable_icc": "true",
    "com.docker.network.bridge.enable_ip_masquerade": "true",
    "com.docker.network.bridge.host_binding_ipv4": "0.0.0.0",
    "com.docker.network.bridge.name": "docker0",
    "com.docker.network.driver.mtu": "1500"
}
```

#### Interprétation des options

| Option | Valeur | Signification |
|---|---|---|
| default_bridge | true | Identifie le bridge par défaut. |
| enable_icc | true | Autorise la communication entre conteneurs. |
| enable_ip_masquerade | true | Active le masquerading IP. |
| host_binding_ipv4 | 0.0.0.0 | Adresse d'écoute IPv4 par défaut pour les ports publiés. |
| name | docker0 | Nom du bridge Linux. |
| mtu | 1500 | Taille maximale d'un paquet IP sur l'interface. |

#### Communication entre conteneurs (ICC)

ICC signifie Inter-Container Communication.

Lorsque `enable_icc` est activé, les conteneurs
connectés au même bridge peuvent communiquer
entre eux, sous réserve des règles de filtrage.

#### Masquerading IP

Le masquerading permet de remplacer l'adresse IP
source privée du conteneur par une adresse IP
de l'hôte lors de la sortie vers un réseau externe.

Dans notre environnement :

```mermaid
flowchart TD
    A["Conteneur<br/>Source : 172.17.0.5"]
    B["Hôte Docker<br/>Masquerading"]
    C["Réseau externe<br/>Source : 192.168.1.139"]

    A --> B
    B --> C

    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef gateway fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef network fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A container
    class B gateway
    class C network
```

Le paramètre `enable_ip_masquerade: true`
confirme que ce mécanisme est activé.

#### Adresse d'écoute des ports publiés

La valeur `0.0.0.0` signifie que, par défaut,
un port publié sans adresse d'écoute explicite
est accessible sur toutes les interfaces IPv4
de l'hôte, sous réserve des règles de filtrage.

!!! warning "Sécurité"
    La publication d'un port sur toutes les
    interfaces peut exposer un service à des
    réseaux non souhaités.

    Il est possible de limiter cette exposition
    en spécifiant une adresse IP d'écoute.

### 4.6 Inspecter les réseaux host et none

#### Réseau host

```bash
docker network inspect host
```

Extrait du résultat :

```json
{
    "Name": "host",
    "Driver": "host",
    "Scope": "local",
    "IPAM": {
        "Driver": "default",
        "Options": null,
        "Config": null
    },
    "Containers": {}
}
```

**Interprétation :**

Le champ `IPAM.Config` est vide, car Docker
n'attribue pas de sous-réseau spécifique aux
conteneurs utilisant le mode host.

Ces conteneurs partagent directement l'espace
réseau du serveur hôte.

Le champ `Containers` est vide, car aucun
conteneur n'utilise actuellement ce réseau.

#### Réseau none

```bash
docker network inspect none
```

Extrait du résultat :

```json
{
    "Name": "none",
    "Driver": "null",
    "Scope": "local",
    "IPAM": {
        "Driver": "default",
        "Options": null,
        "Config": null
    },
    "Containers": {}
}
```

**Interprétation :**

Le réseau none utilise le pilote `null`.

Aucun sous-réseau ni aucune passerelle
ne sont attribués aux conteneurs.

Seule l'interface de bouclage locale est
disponible par défaut.

### 4.7 Comparaison des réseaux intégrés

| Caractéristique | bridge | host | none |
|---|---|---|---|
| Pilote | bridge | host | null |
| Scope | local | local | local |
| Sous-réseau Docker | 172.17.0.0/16 | Aucun | Aucun |
| Passerelle Docker | 172.17.0.1 | Aucune dédiée | Aucune |
| IP privée attribuée | Oui | Non | Non |
| Espace réseau distinct | Oui | Non | Oui |
| Conteneurs connectés | 1 | 0 | 0 |

!!! success "Validation"
    L'inspection des réseaux confirme que
    la configuration réseau de Docker est
    conforme à notre environnement.




## 5. Comprendre le réseau bridge par défaut

Le réseau bridge est le réseau utilisé par défaut
lorsqu'un conteneur est créé sans préciser
l'option `--network`.

Dans cette section, nous allons étudier :

- L'attribution automatique des adresses IP.
- La communication entre conteneurs.
- La résolution des noms de conteneurs.
- L'accès aux services depuis l'hôte Docker.
- La différence entre un port exposé et un port publié.

### 5.1 Déployer plusieurs conteneurs

Nous conservons le conteneur `alpine-01` créé
précédemment et déployons deux nouveaux conteneurs.

```bash
docker run -dit --name alpine-02 alpine sh
docker run -d --name web-01 nginx:alpine
```

**Interprétation des options :**

| Option | Description |
|---|---|
| -d | Exécution en arrière-plan. |
| -i | Maintien de l'entrée standard ouverte. |
| -t | Allocation d'un pseudo-terminal. |
| --name | Attribution d'un nom au conteneur. |

Lors de la création de `web-01`, Docker affiche :

```text
Unable to find image 'nginx:alpine' locally
alpine: Pulling from library/nginx
...
Status: Downloaded newer image for nginx:alpine
```

L'image Nginx n'étant plus disponible localement,
Docker la télécharge automatiquement depuis
Docker Hub avant de créer le conteneur.

#### Vérifier les conteneurs

```bash
docker ps
```

Extrait du résultat :

```text
CONTAINER ID   IMAGE          STATUS   PORTS    NAMES
6b3ec574b9dd   nginx:alpine   Up       80/tcp   web-01
be429e91e6c1   alpine         Up                alpine-02
7692d051d180   alpine         Up                alpine-01
```

Les trois conteneurs sont en cours d'exécution.

La colonne `PORTS` indique que le conteneur
`web-01` expose le port TCP 80.

Cependant, aucun port n'est publié sur l'hôte.

### 5.2 Identifier les adresses IP des conteneurs

```bash
docker network inspect bridge --format '{{range .Containers}}{{.Name}} : {{.IPv4Address}}{{println}}{{end}}'
```

Résultat :

```text
web-01 : 172.17.0.3/16
alpine-01 : 172.17.0.5/16
alpine-02 : 172.17.0.2/16
```

Docker attribue automatiquement une adresse IP
distincte à chaque conteneur grâce à IPAM.

| Conteneur | Adresse IP | Passerelle |
|---|---|---|
| alpine-01 | 172.17.0.5/16 | 172.17.0.1 |
| alpine-02 | 172.17.0.2/16 | 172.17.0.1 |
| web-01 | 172.17.0.3/16 | 172.17.0.1 |

Les trois conteneurs appartiennent au même
sous-réseau `172.17.0.0/16`.

!!! note "Attribution dynamique"
    Les adresses IP ne sont pas nécessairement
    attribuées dans l'ordre de création des
    conteneurs.

    Docker peut réutiliser des adresses IP
    libérées par d'anciens conteneurs.

#### Vérifier les interfaces virtuelles

```bash
bridge link show
```

Extrait du résultat :

```text
17: veth4538f88 ... master docker0 state forwarding
23: veth4525466 ... master docker0 state forwarding
24: vethe1e1e77 ... master docker0 state forwarding
```

**Interprétation :**

- `veth` : interface Ethernet virtuelle.
- `master docker0` : interface rattachée au bridge
  Linux docker0.
- `state forwarding` : interface autorisée à
  transmettre des trames Ethernet.

Nous observons trois interfaces virtuelles
rattachées à docker0, correspondant aux trois
conteneurs actifs.

```mermaid
flowchart TD
    A["Bridge docker0<br/>172.17.0.1/16"]
    B["alpine-01<br/>172.17.0.5"]
    C["alpine-02<br/>172.17.0.2"]
    D["web-01<br/>172.17.0.3"]

    A <-->|veth| B
    A <-->|veth| C
    A <-->|veth| D

    classDef bridge fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A bridge
    class B,C,D container
```

### 5.3 Tester la communication par adresse IP

#### Récupérer les adresses IP dans des variables

```bash
IP_ALPINE02=$(docker inspect --format '{{.NetworkSettings.Networks.bridge.IPAddress}}' alpine-02)

IP_WEB01=$(docker inspect --format '{{.NetworkSettings.Networks.bridge.IPAddress}}' web-01)
```

La syntaxe `$(commande)` permet de récupérer
la sortie d'une commande et de la stocker
dans une variable Bash.

```bash
echo "$IP_ALPINE02"
echo "$IP_WEB01"
```

Résultat :

```text
172.17.0.2
172.17.0.3
```

!!! warning "Syntaxe des variables Bash"
    Un nom de variable ne doit pas contenir
    de tiret, de point ou de barre oblique.

    Il ne doit pas commencer par un chiffre.

    Exemples incorrects :

    - `alpine-02`
    - `172.17.0.2/16`

    Exemples corrects :

    - `IP_ALPINE02`
    - `IP_WEB01`

L'utilisation de variables permet d'automatiser
les tests sans renseigner manuellement les
adresses IP des conteneurs.

#### Tester la communication entre les conteneurs Alpine

```bash
docker exec alpine-01 ping -c 4 "$IP_ALPINE02"
```

Extrait du résultat :

```text
PING 172.17.0.2 (172.17.0.2): 56 data bytes

4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 0.090/0.111/0.142 ms
```

**Interprétation :**

- `4 packets transmitted` : quatre requêtes
  ICMP ont été envoyées.
- `4 packets received` : quatre réponses
  ont été reçues.
- `0% packet loss` : aucune perte de paquet.
- `0.111 ms` : temps moyen d'aller-retour.

La communication entre les deux conteneurs
Alpine fonctionne correctement.

#### Tester la communication avec Nginx

```bash
docker exec alpine-01 ping -c 4 "$IP_WEB01"
```

Extrait du résultat :

```text
PING 172.17.0.3 (172.17.0.3): 56 data bytes

4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 0.054/0.385/1.273 ms
```

Le conteneur `web-01` est également accessible
depuis `alpine-01`.

Les conteneurs appartiennent au même sous-réseau
et l'option `enable_icc` du bridge est activée.

Les faibles temps de réponse s'expliquent
notamment par le fait que les conteneurs
communiquent sur le même hôte.

Il est également possible d'effectuer les tests
sans utiliser de variables :

```bash
docker exec alpine-01 ping -c 4 172.17.0.2
docker exec alpine-01 ping -c 4 172.17.0.3
```

### 5.4 Tester la communication par nom de conteneur

```bash
docker exec alpine-01 ping -c 4 alpine-02
docker exec alpine-01 ping -c 4 web-01
```

Résultat :

```text
ping: bad address 'alpine-02'
ping: bad address 'web-01'
```

Les communications par adresse IP fonctionnent,
mais les communications par nom échouent.

L'erreur `bad address` indique que le nom
demandé n'a pas pu être résolu en adresse IP.

Il ne s'agit donc pas d'un problème de
connectivité IP entre les conteneurs.

#### Examiner la configuration DNS

```bash
docker exec alpine-01 cat /etc/resolv.conf
```

Extrait du résultat :

```text
# Generated by Docker Engine.

nameserver 192.168.1.254
search home

# Based on host file: '/etc/resolv.conf' (legacy)
# Overrides: []
```

**Interprétation :**

| Paramètre | Signification |
|---|---|
| nameserver 192.168.1.254 | Serveur DNS utilisé par le conteneur. |
| search home | Suffixe DNS utilisé pour compléter les noms courts. |
| Generated by Docker Engine | Fichier généré par Docker. |
| Based on host file | Configuration basée sur celle de l'hôte. |
| Overrides: [] | Aucune surcharge DNS spécifique indiquée. |

Le conteneur utilise ici le serveur DNS
du réseau local `192.168.1.254`.

Ce serveur DNS ne connaît pas automatiquement
les noms des conteneurs Docker.

#### Examiner le fichier hosts

```bash
docker exec alpine-01 cat /etc/hosts
```

Résultat :

```text
127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
fe00::          ip6-localnet
ff00::          ip6-mcastprefix
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters
172.17.0.5      7692d051d180
```

Le fichier contient notamment :

- Les entrées de bouclage IPv4 et IPv6.
- Des entrées IPv6 standards.
- L'adresse IP du conteneur lui-même.
- Son nom d'hôte, correspondant ici à son
  identifiant Docker court.

Aucune entrée ne correspond aux conteneurs
`alpine-02` et `web-01`.

#### Effectuer une requête DNS

```bash
docker exec alpine-01 nslookup web-01
```

Résultat :

```text
Server:         192.168.1.254
Address:        192.168.1.254:53

** server can't find web-01.home: NXDOMAIN
** server can't find web-01.home: NXDOMAIN
```

**Interprétation :**

- `Server` : serveur DNS interrogé.
- `192.168.1.254:53` : adresse et port DNS.
- `web-01.home` : nom complété avec le suffixe
  de recherche `home`.
- `NXDOMAIN` : réponse DNS indiquant que
  le nom demandé n'existe pas.

Le serveur DNS répond correctement, mais
ne possède pas d'enregistrement correspondant
au nom demandé.

```mermaid
flowchart TD
    A["alpine-01"]
    B["Serveur DNS<br/>192.168.1.254"]
    C["NXDOMAIN<br/>web-01.home inconnu"]

    A -->|Recherche web-01.home| B
    B -->|Réponse DNS| C

    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef dns fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A container
    class B dns
    class C error
```

!!! important "Limite du bridge par défaut"
    Le bridge par défaut ne fournit pas
    automatiquement la résolution des noms
    entre conteneurs.

    Les réseaux bridge personnalisés permettent
    de résoudre cette limitation grâce au
    serveur DNS intégré de Docker.

### 5.5 Tester la communication applicative

Un ping réussi confirme la connectivité IP,
mais ne garantit pas qu'un service applicatif
est disponible.

Nous allons donc tester le service HTTP
du conteneur Nginx.

#### Accéder au service par adresse IP

```bash
docker exec alpine-01 wget -qO- "http://$IP_WEB01"
```

Extrait du résultat :

```html
<title>Welcome to nginx!</title>
<h1>Welcome to nginx!</h1>
```

**Interprétation :**

Le conteneur `alpine-01` a réussi à établir
une connexion TCP vers le port 80 de `web-01`
et à récupérer sa page HTML.

Ce test valide :

- La connectivité réseau entre les conteneurs.
- L'accessibilité du port TCP 80.
- Le fonctionnement du service HTTP Nginx.

#### Accéder au service par son nom

```bash
docker exec alpine-01 wget -qO- http://web-01
```

Résultat :

```text
wget: bad address 'web-01'
```

La requête HTTP échoue avant même
l'établissement de la connexion TCP,
car le nom `web-01` ne peut pas être résolu.

Le service Nginx fonctionne correctement.
Le problème concerne uniquement la résolution
du nom du conteneur.

### 5.6 Tester l'accès au conteneur depuis l'hôte

#### Vérifier la connectivité IP

Depuis l'hôte Docker :

```bash
ping -c 4 "$IP_WEB01"
```

Extrait du résultat :

```text
4 packets transmitted, 4 received, 0% packet loss
rtt min/avg/max/mdev = 0.035/0.065/0.095/0.021 ms
```

L'hôte Docker peut communiquer directement
avec le conteneur Nginx.

Cela s'explique par la présence de l'interface
docker0 et de la route vers le sous-réseau
`172.17.0.0/16` sur l'hôte.

#### Accéder au service HTTP depuis l'hôte

```bash
curl "http://$IP_WEB01"
```

Extrait du résultat :

```html
<title>Welcome to nginx!</title>
<h1>Welcome to nginx!</h1>
```

Le service Nginx est accessible directement
depuis l'hôte Docker par son adresse IP interne.

Il n'est pas nécessaire de publier un port
pour effectuer ce type d'accès dans notre
configuration réseau.

#### Accéder au service via l'adresse IP de l'hôte

```bash
curl --connect-timeout 3 http://192.168.1.139:80
```

Résultat :

```text
curl: (7) Failed to connect to 192.168.1.139 port 80
after 0 ms: Could not connect to server
```

Contrairement au test précédent, cette requête
cible l'adresse IP de l'hôte et non celle
du conteneur.

Aucune redirection du port 80 de l'hôte
vers le port 80 du conteneur n'a été configurée.

La connexion échoue donc.

#### Vérifier les ports publiés

```bash
docker port web-01
```

La commande ne retourne aucun résultat.

Cela confirme qu'aucun port du conteneur
`web-01` n'est publié sur l'hôte.

```bash
docker ps
```

Extrait du résultat :

```text
IMAGE          STATUS   PORTS    NAMES
nginx:alpine   Up       80/tcp   web-01
alpine         Up                alpine-02
alpine         Up                alpine-01
```

La valeur `80/tcp` indique que le port 80
est déclaré comme exposé par le conteneur.

Elle ne signifie pas que le port 80
est publié sur l'hôte.

```mermaid
flowchart TD
    A["Hôte Docker"]
    B["IP interne du conteneur<br/>172.17.0.3:80"]
    C["IP de l'hôte<br/>192.168.1.139:80"]
    D["Nginx<br/>Welcome to nginx!"]
    E["Échec de connexion<br/>Port non publié"]

    A --> B
    A --> C
    B --> D
    C --> E

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A host
    class B,D success
    class C,E error
```

!!! important "Port exposé et port publié"
    Un port exposé indique un port utilisé
    ou prévu par l'application.

    Un port publié permet d'associer un port
    de l'hôte à un port du conteneur.

    L'exposition seule ne crée aucune
    redirection de port sur l'hôte.

### 5.7 Bilan des tests

| Source | Destination | Résultat |
|---|---|---|
| alpine-01 | IP alpine-02 | Succès |
| alpine-01 | IP web-01 | Succès |
| alpine-01 | Nom alpine-02 | Échec DNS |
| alpine-01 | Nom web-01 | Échec DNS |
| alpine-01 | HTTP 172.17.0.3 | Succès |
| alpine-01 | HTTP web-01 | Échec DNS |
| Hôte Docker | Ping 172.17.0.3 | Succès |
| Hôte Docker | HTTP 172.17.0.3 | Succès |
| Hôte Docker | HTTP 192.168.1.139:80 | Échec de connexion |

### 5.8 Avantages et limites du bridge par défaut

#### Avantages

- Attribution automatique des adresses IP.
- Isolation de l'espace réseau des conteneurs.
- Communication entre conteneurs par adresse IP.
- Accès aux réseaux externes via le masquerading.
- Accès direct aux conteneurs depuis l'hôte.

#### Limites

- Absence de résolution automatique des noms
  de conteneurs.
- Adresses IP susceptibles de changer.
- Publication des ports nécessaire pour accéder
  aux services via les ports de l'hôte.
- Tous les conteneurs utilisant le bridge
  par défaut partagent le même réseau.

!!! tip "Bonne pratique"
    Pour les applications composées de plusieurs
    conteneurs, privilégier les réseaux bridge
    personnalisés afin de bénéficier de la
    résolution DNS intégrée et d'une meilleure
    segmentation réseau.




## 6. Publication des ports Docker

La publication des ports permet de rendre
un service conteneurisé accessible via
une adresse IP et un port de l'hôte Docker.

### 6.1 Comprendre la publication des ports

La syntaxe générale est la suivante :

```bash
docker run -p PORT_HOTE:PORT_CONTENEUR IMAGE
```

Exemple :

```bash
docker run -d --name web-02 -p 8080:80 nginx:alpine
```

Dans cet exemple :

- `8080` : port publié sur l'hôte Docker.
- `80` : port utilisé par Nginx dans le conteneur.
- `tcp` : protocole utilisé par défaut.

Docker configure les mécanismes réseau
nécessaires pour rediriger les connexions
vers le conteneur.

```mermaid
flowchart TD
    A["Client HTTP"]
    B["Hôte Docker<br/>192.168.1.139:8080"]
    C["Redirection Docker"]
    D["Conteneur web-02<br/>172.17.0.5:80"]

    A --> B
    B --> C
    C --> D

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef nat fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B client
    class C nat
    class D container
```

### 6.2 Publier un port avec l'option -p

```bash
docker run -d --name web-02 -p 8080:80 nginx:alpine
```

Vérifier les conteneurs :

```bash
docker ps
```

Extrait du résultat :

```text
NAMES    PORTS
web-02   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
web-01   80/tcp
```

**Interprétation :**

| Élément | Signification |
|---|---|
| 0.0.0.0 | Toutes les adresses IPv4 de l'hôte. |
| 8080 | Port publié sur l'hôte. |
| -> | Association entre les ports. |
| 80/tcp | Port TCP du conteneur. |
| [::] | Toutes les adresses IPv6 de l'hôte. |

Le conteneur `web-01` expose le port 80,
mais ne dispose d'aucun port publié.

Le conteneur `web-02` dispose d'une
publication du port 8080 vers le port 80.

#### Vérifier les ports publiés

```bash
docker port web-02
```

#### Inspecter la configuration des ports

```bash
docker inspect web-02 --format '{{json .HostConfig.PortBindings}}'
```

```bash
docker inspect web-02 --format '{{json .NetworkSettings.Ports}}'
```

Les champs principaux sont :

| Champ | Description |
|---|---|
| HostConfig.PortBindings | Configuration demandée pour la publication. |
| NetworkSettings.Ports | Associations de ports réseau effectives. |
| HostIp | Adresse IP d'écoute sur l'hôte. |
| HostPort | Port publié sur l'hôte. |

### 6.3 Tester l'accès au service publié

Depuis l'hôte Docker :

```bash
curl http://127.0.0.1:8080
curl http://192.168.1.139:8080
```

Pour afficher uniquement les en-têtes HTTP :

```bash
curl -I http://192.168.1.139:8080
```

Résultat attendu :

```text
HTTP/1.1 200 OK
```

Le code HTTP 200 indique que le serveur
web a traité correctement la requête.

Depuis un autre équipement du réseau local,
le service peut être testé à l'adresse :

```text
http://192.168.1.139:8080
```

L'accessibilité dépend également des règles
de filtrage et de la connectivité réseau.

### 6.4 Limiter la publication à une adresse IP

Par défaut, Docker publie les ports sur
toutes les interfaces de l'hôte dans notre
configuration.

Il est possible de limiter cette publication
à une adresse IP spécifique.

#### Publication sur localhost

```bash
docker run -d --name web-03 \
  -p 127.0.0.1:8081:80 nginx:alpine
```

Vérification :

```bash
docker ps
```

Extrait du résultat :

```text
NAMES    PORTS
web-03   127.0.0.1:8081->80/tcp
```

Le port 8081 est publié uniquement sur
l'adresse de bouclage IPv4 de l'hôte.

#### Tester les accès

```bash
curl http://127.0.0.1:8081
```

Résultat attendu : accès au service Nginx.

```bash
curl --connect-timeout 3 http://192.168.1.139:8081
```

Résultat attendu : échec de connexion.

La publication sur localhost ne rend pas
le port 8081 accessible via l'adresse IP
du réseau local.


```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 100}}}%%
flowchart LR
    A["Client LAN"] -->|Accès autorisé| B["web-02<br/>0.0.0.0:8080"]
    C["Client LAN"] -.->|Accès refusé| D["web-03<br/>127.0.0.1:8081"]
    E["Hôte Docker"] -->|Accès local| F["web-02<br/>0.0.0.0:8080"]
    G["Hôte Docker"] -->|Accès local| H["web-03<br/>127.0.0.1:8081"]

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C,E,G client
    class B,D,F,H container

    linkStyle 0,2,3 stroke:#16a34a,stroke-width:2px
    linkStyle 1 stroke:#dc2626,stroke-width:2px
```



!!! tip "Cas d'utilisation"
    Lorsqu'un reverse proxy installé sur l'hôte
    doit accéder à une application conteneurisée,
    la publication sur localhost permet d'éviter
    d'exposer directement son port sur le réseau.

!!! note
    Cette restriction concerne le port publié.
    Elle n'interdit pas nécessairement l'accès
    direct à l'adresse IP interne du conteneur.

### 6.5 Publication automatique avec l'option -P

L'option `-P` permet de publier automatiquement
les ports déclarés comme exposés.

```bash
docker run -d --name web-04 -P nginx:alpine
```

Vérification :

```bash
docker ps
```

Extrait du résultat :

```text
NAMES    PORTS
web-04   0.0.0.0:32768->80/tcp, [::]:32768->80/tcp
```

Docker a automatiquement attribué le port
32768 de l'hôte au port 80 du conteneur.

Le port attribué peut être différent lors
d'une nouvelle création du conteneur.

#### Récupérer automatiquement le port publié

```bash
PORT_WEB04=$(docker inspect --format '{{(index (index .NetworkSettings.Ports "80/tcp") 0).HostPort}}' web-04)
```

```bash
echo "$PORT_WEB04"
```

Valeur attendue dans notre environnement :

```text
32768
```

La commande récupère le port de l'hôte
associé au port TCP 80 du conteneur.

Tester ensuite le service :

```bash
curl -I "http://127.0.0.1:$PORT_WEB04"
```

#### Comparaison entre -p et -P

| Caractéristique | -p | -P |
|---|---|---|
| Publication | Manuelle | Automatique |
| Choix du port hôte | Possible | Automatique |
| Tous les ports exposés | Non | Oui |
| Port prévisible | Si spécifié | Non garanti |

### 6.6 Comprendre les conflits de ports

Le port 8080 est déjà publié par `web-02`.

Tentons de publier le même port pour
un autre conteneur :

```bash
docker run -d --name web-05 -p 8080:80 nginx:alpine
```

Cette opération doit échouer, car le port
8080 est déjà utilisé sur les mêmes adresses
d'écoute avec le protocole TCP.

Exemple de message d'erreur possible :

```text
Bind for 0.0.0.0:8080 failed:
port is already allocated
```

#### Vérifier l'état du conteneur

```bash
docker ps -a --filter name=web-05
```

Un échec lors du démarrage peut laisser
un conteneur à l'état Created.

Si le conteneur existe et n'est pas actif,
il peut être supprimé :

```bash
docker rm web-05
```

#### Résoudre le conflit

Utiliser un autre port disponible :

```bash
docker run -d --name web-05 -p 8082:80 nginx:alpine
```

Vérification :

```bash
docker ps
```

Extrait du résultat :

```text
NAMES    PORTS
web-05   0.0.0.0:8082->80/tcp, [::]:8082->80/tcp
web-02   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
```

Les deux conteneurs sont actifs et utilisent
le même port interne TCP 80, mais des ports
différents sur l'hôte.

!!! important "Isolation des ports"
    Chaque conteneur utilisant le réseau bridge
    possède son propre espace réseau.

    Plusieurs conteneurs peuvent donc utiliser
    simultanément le même port interne.

    En revanche, leurs publications ne doivent
    pas entrer en conflit sur l'hôte.

### 6.7 Comprendre l'instruction EXPOSE

L'instruction `EXPOSE` permet de déclarer
dans une image Docker les ports prévus
pour l'application.

```dockerfile
EXPOSE 80
```

Inspecter les ports déclarés dans l'image :

```bash
docker image inspect nginx:alpine --format '{{json .Config.ExposedPorts}}'
```

Résultat attendu :

```json
{"80/tcp":{}}
```

L'instruction EXPOSE :

- Documente les ports prévus pour l'application.
- Fournit les informations utilisées par `-P`.
- Ne publie pas de port sur l'hôte.
- Ne démarre pas de service.
- Ne constitue pas une règle de pare-feu.

#### Comparaison

| Instruction | Fonction |
|---|---|
| EXPOSE 80 | Déclaration du port interne. |
| -p 8080:80 | Publication explicite du port. |
| -P | Publication automatique des ports exposés. |

### 6.8 Publication TCP et UDP

Docker permet de préciser le protocole
utilisé lors de la publication d'un port.

#### Publication TCP

```bash
-p 8080:80/tcp
```

#### Publication UDP

```bash
-p 5353:53/udp
```

#### Publication TCP et UDP

```bash
-p 5353:53/tcp -p 5353:53/udp
```

TCP et UDP utilisent des espaces de ports
distincts.

Un même numéro de port peut donc être
publié pour les deux protocoles.

| Protocole | Exemples de services |
|---|---|
| TCP | HTTP, HTTPS, SSH, MariaDB |
| UDP | NTP, DHCP, certains VPN |
| TCP et UDP | DNS |

Lorsque le protocole n'est pas précisé,
Docker utilise TCP par défaut.

Dans ce laboratoire, nous avons uniquement
déployé des services HTTP sur TCP.

### 6.9 Vérifier les ports au niveau du système Linux

La commande `ss` permet d'analyser
les sockets réseau du système.

```bash
ss -lntp
```

**Signification des options :**

| Option | Description |
|---|---|
| -l | Afficher les sockets en écoute. |
| -n | Afficher les adresses et ports numériques. |
| -t | Afficher les sockets TCP. |
| -p | Afficher les processus associés. |

Extrait du résultat :

```text
State    Local Address:Port
LISTEN   0.0.0.0:8080
LISTEN   0.0.0.0:8082
LISTEN   0.0.0.0:32768
LISTEN   0.0.0.0:22
LISTEN   127.0.0.1:8081
LISTEN   [::]:8080
LISTEN   [::]:8082
LISTEN   [::]:32768
LISTEN   [::]:22
```

**Interprétation :**

- `LISTEN` : socket en attente de connexions.
- `0.0.0.0` : écoute sur toutes les adresses IPv4.
- `127.0.0.1` : écoute sur le bouclage IPv4.
- `[::]` : écoute sur toutes les adresses IPv6.
- `22` : port utilisé par le service SSH.
- `8080`, `8081`, `8082` et `32768` :
  ports publiés par Docker.

Le résultat confirme les différentes
adresses d'écoute configurées lors
de la création des conteneurs.

#### Comprendre les colonnes Recv-Q et Send-Q

Dans le cas des sockets TCP en écoute :

| Colonne | Description |
|---|---|
| Recv-Q | Connexions en attente d'acceptation. |
| Send-Q | Taille maximale de la file d'attente. |
| Local Address:Port | Adresse et port locaux. |
| Peer Address:Port | Adresse et port distants. |
| Process | Processus associé à la socket. |

Dans notre résultat, `Recv-Q` vaut 0
pour toutes les sockets affichées.

Aucune connexion n'était en attente
d'acceptation au moment de la vérification.

!!! note "Privilèges"
    La colonne Process peut rester vide lorsque
    la commande est exécutée avec un utilisateur
    non privilégié.

    Pour obtenir davantage d'informations :

    ```bash
    sudo ss -lntp
    ```

!!! note "Mécanismes de publication"
    Docker peut utiliser des règles NAT et,
    selon sa configuration, un processus
    docker-proxy.

    La commande ss seule ne suffit donc pas
    à identifier toutes les publications Docker.

    Utiliser également docker port et
    docker inspect.

### 6.10 Vérifier les adresses IP des conteneurs

```bash
docker network inspect bridge --format '{{range .Containers}}{{.Name}} : {{.IPv4Address}}{{println}}{{end}}'
```

Résultat :

```text
alpine-01 : 172.17.0.2/16
web-03 : 172.17.0.6/16
web-01 : 172.17.0.4/16
web-02 : 172.17.0.5/16
web-04 : 172.17.0.7/16
alpine-02 : 172.17.0.3/16
web-05 : 172.17.0.8/16
```

Les sept conteneurs sont connectés
au réseau bridge par défaut.

Chaque conteneur possède une adresse IP
distincte dans le sous-réseau 172.17.0.0/16.

Certaines adresses IP ont changé depuis
les manipulations précédentes, à la suite
de la recréation des conteneurs.

!!! warning "Adresses IP dynamiques"
    Une adresse IP attribuée automatiquement
    à un conteneur n'est pas garantie
    dans le temps.

    Il est préférable d'utiliser la résolution
    DNS des réseaux Docker personnalisés
    pour les communications entre applications.

### 6.11 Architecture finale du laboratoire

```mermaid
flowchart LR
    A["Hôte : 8080"] --> B["web-02 : 80"]
    C["Localhost : 8081"] --> D["web-03 : 80"]
    E["Hôte : 32768"] --> F["web-04 : 80"]
    G["Hôte : 8082"] --> H["web-05 : 80"]

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C,E,G host
    class B,D,F,H container
```

| Conteneur | Adresse IP | Port interne | Port publié |
|---|---|---|---|
| alpine-01 | 172.17.0.2 | - | Aucun |
| alpine-02 | 172.17.0.3 | - | Aucun |
| web-01 | 172.17.0.4 | 80/tcp | Aucun |
| web-02 | 172.17.0.5 | 80/tcp | 8080 |
| web-03 | 172.17.0.6 | 80/tcp | 127.0.0.1:8081 |
| web-04 | 172.17.0.7 | 80/tcp | 32768 |
| web-05 | 172.17.0.8 | 80/tcp | 8082 |

### 6.12 Bonnes pratiques

- Publier uniquement les ports nécessaires.
- Limiter les adresses d'écoute selon les besoins.
- Éviter les conflits de ports sur l'hôte.
- Vérifier les publications avec docker port.
- Ne pas confondre EXPOSE et publication.
- Contrôler les règles de filtrage réseau.
- Éviter de coder en dur les IP dynamiques
  des conteneurs.




## 7. Créer un réseau Docker personnalisé

Les réseaux Docker personnalisés permettent
de segmenter les applications et de maîtriser
leur configuration réseau.

Contrairement au bridge par défaut, ils
permettent notamment de bénéficier de la
résolution DNS intégrée de Docker.

### 7.1 Objectifs

- Créer un réseau bridge personnalisé.
- Définir un sous-réseau et une passerelle.
- Configurer une plage d'attribution dynamique.
- Attribuer des adresses IP statiques.
- Connecter des conteneurs à un réseau.
- Examiner les interfaces et les routes Linux.

### 7.2 Bridge par défaut et bridge personnalisé

| Caractéristique | Bridge par défaut | Bridge personnalisé |
|---|---|---|
| Création automatique | Oui | Non |
| Communication par IP | Oui | Oui |
| Résolution DNS intégrée des noms | Non | Oui |
| Sous-réseau configurable à la création | Non applicable | Oui |
| Segmentation par application | Limitée | Oui |
| Attribution manuelle des IP avec --ip | Non | Oui |

Les réseaux personnalisés permettent de
regrouper les conteneurs appartenant à une
même application.

Par exemple, une application web et sa base
de données peuvent partager un réseau dédié,
distinct des réseaux utilisés par les autres
applications.

### 7.3 Créer un premier réseau personnalisé

La syntaxe générale est la suivante :

```bash
docker network create [OPTIONS] NOM_RESEAU
```

Créons un réseau bridge personnalisé sans
préciser de plan d'adressage.

```bash
docker network create --driver bridge net-test
```

Vérifier sa création :

```bash
docker network ls
```

Extrait du résultat :

```text
NETWORK ID     NAME       DRIVER    SCOPE
494aeb79d91a   bridge     bridge    local
cdcfa0d05328   net-test   bridge    local
```

**Interprétation :**

- `NETWORK ID` : identifiant unique du réseau.
- `NAME` : nom logique du réseau Docker.
- `DRIVER` : pilote réseau utilisé.
- `SCOPE local` : réseau limité à cet hôte Docker.

Lorsque le sous-réseau n'est pas précisé,
Docker sélectionne automatiquement un bloc
d'adresses disponible dans ses pools IPAM.

Dans notre laboratoire, le réseau net-test
utilise le sous-réseau `172.18.0.0/16`,
comme le confirment les interfaces et les
routes Linux observées plus loin.

### 7.4 Créer un réseau avec un plan d'adressage personnalisé

Avant de créer un réseau, il est important
de vérifier les sous-réseaux déjà utilisés.

```bash
ip route
```

```bash
docker network inspect $(docker network ls -q) --format '{{.Name}} : {{json .IPAM.Config}}'
```

Ces vérifications permettent de détecter
d'éventuels chevauchements avec les réseaux
Docker et les routes existantes.

Il faut également tenir compte des réseaux
distants, notamment ceux accessibles via
un VPN ou un réseau d'entreprise.

#### Créer le réseau net-app

```bash
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/24 \
  --gateway 172.20.0.1 \
  --ip-range 172.20.0.128/25 \
  net-app
```

**Interprétation des paramètres :**

| Paramètre | Valeur | Description |
|---|---|---|
| --driver | bridge | Pilote réseau utilisé. |
| --subnet | 172.20.0.0/24 | Sous-réseau des conteneurs. |
| --gateway | 172.20.0.1 | Passerelle du réseau. |
| --ip-range | 172.20.0.128/25 | Pool d'attribution dynamique. |
| net-app | - | Nom du réseau personnalisé. |

#### Comprendre le plan d'adressage

| Élément | Valeur |
|---|---|
| Adresse réseau | 172.20.0.0 |
| Masque | 255.255.255.0 |
| Préfixe CIDR | /24 |
| Nombre total d'adresses | 256 |
| Passerelle | 172.20.0.1 |
| Plage statique possible hors pool | 172.20.0.2 à 172.20.0.127 |
| Pool dynamique | 172.20.0.128/25 |
| Plage dynamique utilisable | 172.20.0.128 à 172.20.0.254 |
| Adresse broadcast | 172.20.0.255 |

Le sous-réseau /24 contient 256 adresses.

L'adresse réseau, l'adresse broadcast et
l'adresse de la passerelle ne doivent pas
être attribuées aux conteneurs.

L'option `--ip-range` limite l'attribution
automatique des adresses IP à une partie
du sous-réseau.

```mermaid
flowchart TD
    A["net-app<br/>172.20.0.0/24"]
    B["Hors pool dynamique<br/>.0 à .127"]
    C["Pool dynamique<br/>.128 à .255"]

    A --> B
    A --> C

    classDef network fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef static fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef dynamic fill:#dcfce7,stroke:#16a34a,color:#166534

    class A network
    class B static
    class C dynamic
```

!!! important "Sous-réseau et pool dynamique"
    L'option --ip-range ne crée pas un
    nouveau sous-réseau.

    Tous les conteneurs conservent le masque
    /24 défini avec --subnet.

    Le bloc /25 sert uniquement à limiter
    l'attribution automatique des adresses.

### 7.5 Inspecter les réseaux personnalisés

```bash
docker network ls
```

Résultat :

```text
NETWORK ID     NAME       DRIVER    SCOPE
494aeb79d91a   bridge     bridge    local
cd9bc4d94c03   host       host      local
9de5381cdced   net-app    bridge    local
cdcfa0d05328   net-test   bridge    local
1cfad9fcdcf2   none       null      local
```

Docker dispose désormais de cinq réseaux :

- Trois réseaux créés par défaut.
- Deux réseaux personnalisés : net-test et net-app.

Pour afficher uniquement les réseaux
personnalisés :

```bash
docker network ls --filter type=custom
```

#### Vérifier la configuration IPAM

```bash
docker network inspect net-app --format '{{json .IPAM.Config}}'
```

Résultat :

```json
[{"Subnet":"172.20.0.0/24","IPRange":"172.20.0.128/25","Gateway":"172.20.0.1"}]
```

**Interprétation :**

| Champ | Valeur | Signification |
|---|---|---|
| Subnet | 172.20.0.0/24 | Sous-réseau principal. |
| IPRange | 172.20.0.128/25 | Pool d'attribution dynamique. |
| Gateway | 172.20.0.1 | Passerelle des conteneurs. |

La configuration IPAM correspond exactement
aux paramètres définis lors de la création
du réseau.

IPAM signifie IP Address Management.

Il assure notamment la gestion des
sous-réseaux et l'allocation des adresses IP
aux conteneurs.

### 7.6 Déployer des conteneurs sur le réseau personnalisé

L'option `--network` permet de sélectionner
le réseau auquel un conteneur sera connecté
lors de sa création.

#### Déployer un conteneur Alpine

```bash
docker run -dit \
  --name client-app \
  --network net-app \
  alpine sh
```

#### Déployer un conteneur Nginx

```bash
docker run -d \
  --name web-app \
  --network net-app \
  nginx:alpine
```

Ces deux conteneurs ne disposent pas
d'adresse IP définie manuellement.

Docker leur attribue automatiquement une
adresse disponible dans le pool dynamique.

Les adresses effectivement attribuées
dans notre laboratoire sont :

| Conteneur | Adresse IP |
|---|---|
| client-app | 172.20.0.128/24 |
| web-app | 172.20.0.129/24 |

Les deux adresses appartiennent bien
au pool `172.20.0.128/25`.

!!! note "Adresse 172.20.0.128"
    L'adresse 172.20.0.128 est utilisable
    dans cette configuration.

    Le sous-réseau réel est 172.20.0.0/24.

    L'adresse .128 n'est donc pas une
    adresse réseau réservée.

    Le bloc /25 représente uniquement
    le pool d'attribution dynamique.

### 7.7 Attribuer une adresse IP statique

Docker permet de définir manuellement
l'adresse IP d'un conteneur à l'aide
de l'option `--ip`.

```bash
docker run -d \
  --name web-static \
  --network net-app \
  --ip 172.20.0.10 \
  nginx:alpine
```

L'adresse 172.20.0.10 appartient au
sous-réseau 172.20.0.0/24, mais se trouve
en dehors du pool dynamique.

Cela permet de limiter les risques de
conflits avec les allocations automatiques.

#### Vérifier l'adresse IP

```bash
docker inspect web-static --format '{{(index .NetworkSettings.Networks "net-app").IPAddress}}'
```

Résultat :

```text
172.20.0.10
```

L'adresse IP statique demandée a bien
été attribuée au conteneur.

#### Comprendre le template Go

| Élément | Description |
|---|---|
| .NetworkSettings.Networks | Réseaux auxquels le conteneur est connecté. |
| index | Accès à une clé dans une structure de données. |
| "net-app" | Nom du réseau recherché. |
| .IPAddress | Adresse IPv4 du conteneur. |

L'utilisation de `index` est nécessaire
ici pour accéder à une clé contenant
un tiret.

La notation suivante est incorrecte :

```bash
docker inspect web-static --format '{{.NetworkSettings.Networks.net-app.IPAddress}}'
```

Le tiret présent dans le nom du réseau
empêche son utilisation directe comme
identifiant dans cette expression Go.

!!! tip "Bonne pratique"
    Privilégier la résolution DNS intégrée
    pour les communications entre applications.

    Les adresses IP statiques doivent être
    réservées aux besoins spécifiques.

### 7.8 Vérifier les interfaces réseau Linux

La création d'un réseau bridge personnalisé
entraîne la création d'une interface bridge
au niveau du système Linux.

```bash
ip -br addr
```

Extrait du résultat :

```text
enp0s3           UP      192.168.1.139/24
docker0          UP      172.17.0.1/16
br-cdcfa0d05328  DOWN    172.18.0.1/16
br-9de5381cdced  UP      172.20.0.1/24
```

**Interprétation :**

| Interface | Réseau associé | Adresse IPv4 |
|---|---|---|
| enp0s3 | Réseau local | 192.168.1.139/24 |
| docker0 | bridge | 172.17.0.1/16 |
| br-cdcfa0d05328 | net-test | 172.18.0.1/16 |
| br-9de5381cdced | net-app | 172.20.0.1/24 |

Par défaut, Docker nomme les interfaces
bridge personnalisées en utilisant le
préfixe `br-` suivi des 12 premiers
caractères de l'identifiant du réseau.

Par exemple :

```text
NETWORK ID : 9de5381cdced
NETWORK    : net-app
INTERFACE  : br-9de5381cdced
```

#### Comprendre l'état DOWN de net-test

L'interface br-cdcfa0d05328 apparaît
avec l'état DOWN.

Aucune interface veth active n'est
rattachée à ce bridge dans notre
laboratoire.

Cet état est normal pour un réseau
bridge ne disposant pas de liaison active.

Il ne signifie pas que le réseau Docker
a été supprimé ou que sa création a échoué.

### 7.9 Vérifier les interfaces veth

```bash
sudo bridge link show
```

Extrait du résultat :

```text
30: veth0eb0324 ... master docker0 state forwarding
33: vethfc3e262 ... master docker0 state forwarding
34: vethd007831 ... master docker0 state forwarding
35: veth9b773fa ... master docker0 state forwarding
36: veth010aa72 ... master docker0 state forwarding
37: veth9f5134e ... master docker0 state forwarding
40: veth2879728 ... master docker0 state forwarding

43: veth74278b0 ... master br-9de5381cdced state forwarding
44: vethc5e12ef ... master br-9de5381cdced state forwarding
45: veth05877b6 ... master br-9de5381cdced state forwarding
```

**Interprétation :**

- Sept interfaces veth sont rattachées
  au bridge docker0.
- Trois interfaces veth sont rattachées
  au bridge br-9de5381cdced.
- Aucune interface veth n'est rattachée
  au bridge br-cdcfa0d05328.
- L'état forwarding indique que les
  interfaces peuvent transmettre des trames.

Chaque conteneur connecté à un réseau
bridge dispose d'une liaison virtuelle
entre son espace réseau et celui de l'hôte.

```mermaid
flowchart TD
    A["net-app<br/>br-9de5381cdced"]
    B["client-app"]
    C["web-app"]
    D["web-static"]

    A <-->|veth| B
    A <-->|veth| C
    A <-->|veth| D

    classDef bridge fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A bridge
    class B,C,D container
```

#### Résoudre l'erreur bridge : commande introuvable

Avec un utilisateur non privilégié,
la commande suivante peut échouer :

```bash
bridge link show
```

Erreur rencontrée :

```text
-bash: bridge : commande introuvable
```

Dans notre laboratoire, la commande
fonctionne avec sudo :

```bash
sudo bridge link show
```

Cela indique que la commande est installée,
mais que son répertoire est probablement
absent du PATH de l'utilisateur.

Pour vérifier cette hypothèse :

```bash
echo "$PATH"
ls -l /usr/sbin/bridge
```

Si le binaire se trouve dans /usr/sbin,
il est également possible de l'appeler
avec son chemin absolu :

```bash
/usr/sbin/bridge link show
```

Il n'est pas nécessaire de réinstaller
iproute2 lorsque la commande est déjà
disponible avec sudo.

### 7.10 Examiner la table de routage

```bash
ip route
```

Résultat :

```text
default via 192.168.1.254 dev enp0s3 proto dhcp src 192.168.1.139 metric 1002

172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1

172.18.0.0/16 dev br-cdcfa0d05328 proto kernel scope link src 172.18.0.1 linkdown

172.20.0.0/24 dev br-9de5381cdced proto kernel scope link src 172.20.0.1

192.168.1.0/24 dev enp0s3 proto dhcp scope link src 192.168.1.139 metric 1002
```

#### Interprétation des routes

| Destination | Interface | Description |
|---|---|---|
| default | enp0s3 | Route par défaut via 192.168.1.254. |
| 172.17.0.0/16 | docker0 | Réseau bridge par défaut. |
| 172.18.0.0/16 | br-cdcfa0d05328 | Réseau net-test. |
| 172.20.0.0/24 | br-9de5381cdced | Réseau net-app. |
| 192.168.1.0/24 | enp0s3 | Réseau local de l'hôte. |

#### Signification des paramètres

| Paramètre | Description |
|---|---|
| dev | Interface utilisée pour atteindre la destination. |
| proto kernel | Route créée automatiquement par le noyau. |
| proto dhcp | Route associée à la configuration DHCP. |
| scope link | Réseau directement connecté. |
| src | Adresse source IPv4 privilégiée pour cette route. |
| linkdown | Liaison réseau actuellement inactive. |
| metric | Coût utilisé dans la sélection des routes comparables. |

La création des réseaux personnalisés
entraîne l'apparition de nouvelles routes
directement connectées sur l'hôte.

Ces routes permettent au système Linux
de déterminer quelle interface utiliser
pour atteindre les adresses des conteneurs.

Par exemple, pour joindre 172.20.0.10,
l'hôte utilise l'interface br-9de5381cdced.

!!! note "Routage et isolation"
    La présence de routes vers plusieurs
    réseaux Docker ne signifie pas que
    tous les conteneurs peuvent communiquer
    librement entre ces réseaux.

    Docker configure également des règles
    de filtrage réseau.

    L'isolation sera étudiée dans une
    section dédiée.

### 7.11 Vérifier les conteneurs connectés à net-app

```bash
docker network inspect net-app --format '{{range .Containers}}{{.Name}} : {{.IPv4Address}}{{println}}{{end}}'
```

Résultat :

```text
web-app : 172.20.0.129/24
web-static : 172.20.0.10/24
client-app : 172.20.0.128/24
```

La configuration IPAM est correctement
appliquée.

Les conteneurs client-app et web-app
ont reçu des adresses dynamiques.

Le conteneur web-static utilise
l'adresse statique demandée.

| Conteneur | Adresse IP | Attribution |
|---|---|---|
| client-app | 172.20.0.128/24 | Dynamique |
| web-app | 172.20.0.129/24 | Dynamique |
| web-static | 172.20.0.10/24 | Statique |

#### Architecture du réseau net-app

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 50, "rankSpacing": 60}}}%%
flowchart TD
    A["net-app<br/>172.20.0.0/24<br/>GW : 172.20.0.1"]
    B["client-app<br/>172.20.0.128"]
    C["web-app<br/>172.20.0.129"]
    D["web-static<br/>172.20.0.10"]

    A --> B
    A --> C
    A --> D

    classDef network fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef dynamic fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef static fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A network
    class B,C dynamic
    class D static
```

### 7.12 Architecture globale du laboratoire

Nous disposons désormais de trois
réseaux de type bridge.

| Réseau | Sous-réseau | Passerelle | Conteneurs connectés |
|---|---|---|---|
| bridge | 172.17.0.0/16 | 172.17.0.1 | 7 |
| net-test | 172.18.0.0/16 | 172.18.0.1 | 0 |
| net-app | 172.20.0.0/24 | 172.20.0.1 | 3 |

```mermaid
flowchart LR
    A["docker0<br/>172.17.0.0/16"] --> B["7 conteneurs"]
    C["br-cdcfa0d05328<br/>172.18.0.0/16"] --> D["Aucun conteneur"]
    E["br-9de5381cdced<br/>172.20.0.0/24"] --> F["3 conteneurs"]

    classDef bridge fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef active fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef inactive fill:#f1f5f9,stroke:#64748b,color:#475569

    class A,C,E bridge
    class B,F active
    class D inactive
```

### 7.13 Récapitulatif des commandes

| Commande ou option | Fonction |
|---|---|
| docker network create | Créer un réseau. |
| --driver bridge | Sélectionner le pilote bridge. |
| --subnet | Définir le sous-réseau. |
| --gateway | Définir la passerelle. |
| --ip-range | Définir le pool dynamique. |
| --network | Connecter un conteneur à un réseau lors de sa création. |
| --ip | Attribuer une adresse IPv4 statique. |
| docker network inspect | Inspecter la configuration réseau. |
| ip -br addr | Afficher les interfaces et leurs adresses. |
| bridge link show | Afficher les interfaces rattachées aux bridges. |
| ip route | Examiner la table de routage. |

### 7.14 Bonnes pratiques

- Créer des réseaux dédiés aux applications.
- Éviter les chevauchements de sous-réseaux.
- Définir un plan d'adressage cohérent.
- Séparer les adresses statiques du pool dynamique.
- Privilégier les noms DNS plutôt que les IP.
- Vérifier les interfaces et les routes Linux.
- Limiter les communications aux besoins réels
  des applications.




## 8. Communication entre conteneurs

Les conteneurs connectés à un même réseau
bridge Docker peuvent communiquer directement
entre eux.

Cette section étudie les communications
au niveau Ethernet, IP, TCP et HTTP.

### 8.1 Objectifs

- Vérifier la configuration réseau des conteneurs.
- Tester la connectivité ICMP.
- Comprendre le fonctionnement du protocole ARP.
- Examiner la table MAC du bridge Linux.
- Tester les communications applicatives HTTP.
- Diagnostiquer un port fermé.
- Vérifier la connectivité vers Internet.
- Observer l'isolation entre réseaux Docker.
- Analyser les logs des communications HTTP.

Nous utiliserons les conteneurs suivants :

| Conteneur | Adresse IP | Rôle |
|---|---|---|
| client-app | 172.20.0.128 | Client Alpine |
| web-app | 172.20.0.129 | Serveur Nginx |
| web-static | 172.20.0.10 | Serveur Nginx |

Ces trois conteneurs appartiennent au réseau
net-app (172.20.0.0/24).

### 8.2 Examiner la configuration réseau du client

Afficher les interfaces réseau du conteneur :

```bash
docker exec client-app ip addr
```

Extrait du résultat :

```text
2: eth0@if43: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue state UP
    link/ether a6:30:2b:7f:86:96 brd ff:ff:ff:ff:ff:ff
    inet 172.20.0.128/24 brd 172.20.0.255 scope global eth0
       valid_lft forever preferred_lft forever
```

**Interprétation :**

| Champ | Valeur | Signification |
|---|---|---|
| Interface | eth0 | Interface réseau du conteneur. |
| if43 | 43 | Index de l'interface veth correspondante sur l'hôte. |
| MTU | 1500 | Taille maximale d'un paquet IP sans fragmentation sur cette interface. |
| link/ether | a6:30:2b:7f:86:96 | Adresse MAC du conteneur. |
| inet | 172.20.0.128/24 | Adresse IPv4 et préfixe réseau. |
| brd | 172.20.0.255 | Adresse de broadcast. |
| state | UP | Interface opérationnelle. |

L'adresse IPv4 appartient au pool dynamique
défini lors de la création du réseau net-app.

#### Examiner la table de routage

```bash
docker exec client-app ip route
```

Résultat :

```text
default via 172.20.0.1 dev eth0
172.20.0.0/24 dev eth0 scope link src 172.20.0.128
```

La première route est utilisée pour atteindre
les destinations situées en dehors du
sous-réseau local.

La seconde indique que le réseau
172.20.0.0/24 est directement accessible
depuis l'interface eth0.

Par conséquent, les communications entre
client-app, web-app et web-static ne
nécessitent pas de routage via la passerelle.

### 8.3 Tester la connectivité ICMP

Le protocole ICMP permet notamment de vérifier
la joignabilité IP d'un équipement.

La commande ping utilise des messages
ICMP Echo Request et Echo Reply.

#### Tester la passerelle

```bash
docker exec client-app ping -c 4 172.20.0.1
```

Résultat :

```text
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 0.074/0.096/0.116 ms
```

Le conteneur peut joindre la passerelle
du réseau net-app.

#### Tester le conteneur web-app

```bash
docker exec client-app ping -c 4 172.20.0.129
```

Résultat :

```text
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 0.071/0.142/0.326 ms
```

#### Tester le conteneur web-static

```bash
docker exec client-app ping -c 4 172.20.0.10
```

Résultat :

```text
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 0.074/0.111/0.174 ms
```

#### Synthèse des résultats

| Destination | Paquets reçus | Perte | Latence moyenne |
|---|---|---|---|
| Passerelle | 4/4 | 0 % | 0.096 ms |
| web-app | 4/4 | 0 % | 0.142 ms |
| web-static | 4/4 | 0 % | 0.111 ms |

Les trois destinations sont joignables.

Les faibles latences s'expliquent notamment
par le fait que les conteneurs se trouvent
sur le même hôte Docker.

```mermaid
flowchart TD
    A["client-app<br/>172.20.0.128"]
    B["Bridge net-app"]
    C["web-app<br/>172.20.0.129"]
    D["web-static<br/>172.20.0.10"]

    A <-->|ICMP| B
    B <--> C
    B <--> D

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef bridge fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef server fill:#dcfce7,stroke:#16a34a,color:#166534

    class A client
    class B bridge
    class C,D server
```

!!! important "Connectivité réseau"
    Un ping réussi confirme la connectivité
    ICMP, mais ne garantit pas qu'un service
    applicatif est disponible.

### 8.4 Comprendre le protocole ARP

ARP signifie Address Resolution Protocol.

Ce protocole permet d'associer une adresse
IPv4 à une adresse MAC sur un réseau local.

Lorsqu'un conteneur souhaite communiquer
avec un autre conteneur du même sous-réseau,
il doit connaître son adresse MAC.

Si cette adresse est inconnue, une requête
ARP est envoyée en broadcast.

Le destinataire répond en indiquant
son adresse MAC.

#### Examiner la table des voisins

```bash
docker exec client-app ip neigh
```

Résultat :

```text
172.20.0.129 dev eth0 lladdr 02:b6:d8:ed:9c:2b used 0/0/0 probes 4 STALE
172.20.0.1 dev eth0 lladdr ca:69:04:e0:11:56 used 0/0/0 probes 4 STALE
172.20.0.10 dev eth0 lladdr 6a:4e:90:ec:4a:f7 used 0/0/0 probes 4 STALE
```

**Interprétation des champs :**

| Champ | Signification |
|---|---|
| Adresse IP | Adresse du voisin réseau. |
| dev eth0 | Interface utilisée pour joindre le voisin. |
| lladdr | Adresse MAC associée à l'adresse IP. |
| used | Informations temporelles relatives à l'entrée. |
| probes | Compteur de sondes de résolution ou de vérification. |
| STALE | Adresse MAC connue, joignabilité non confirmée récemment. |

#### Les principaux états des voisins

| État | Signification |
|---|---|
| REACHABLE | Joignabilité récemment confirmée. |
| STALE | Adresse MAC connue, mais confirmation ancienne. |
| DELAY | Attente avant une vérification active. |
| PROBE | Vérification active de la joignabilité. |
| INCOMPLETE | Résolution de l'adresse MAC en cours. |
| FAILED | Échec de la résolution ou de la vérification. |
| PERMANENT | Entrée permanente. |

L'état STALE observé dans notre laboratoire
est normal et ne constitue pas une erreur.

#### Vérifier les adresses MAC avec Docker

```bash
docker network inspect net-app --format '{{range .Containers}}{{.Name}} : {{.IPv4Address}} : {{.MacAddress}}{{println}}{{end}}'
```

Résultat :

```text
web-app : 172.20.0.129/24 : 02:b6:d8:ed:9c:2b
web-static : 172.20.0.10/24 : 6a:4e:90:ec:4a:f7
client-app : 172.20.0.128/24 : a6:30:2b:7f:86:96
```

Les adresses MAC de web-app et web-static
correspondent exactement aux entrées
présentes dans la table des voisins
de client-app.

#### Fonctionnement d'une communication ARP et ICMP

Le diagramme suivant représente le principe
d'une communication lorsque l'adresse MAC
du destinataire n'est pas encore connue.

```mermaid
sequenceDiagram
    participant C as client-app
    participant W as web-app

    C->>W: Requête ARP (broadcast)
    W-->>C: Réponse ARP avec MAC
    C->>W: ICMP Echo Request
    W-->>C: ICMP Echo Reply
```

Une fois l'adresse MAC connue, elle peut
être réutilisée pour les communications
suivantes.

### 8.5 Examiner la table MAC du bridge Linux

Un bridge Linux fonctionne comme un
commutateur Ethernet virtuel.

Il utilise une table appelée FDB
(Forwarding Database).

Cette table associe les adresses MAC
aux interfaces du bridge.

#### Afficher la table FDB

```bash
sudo bridge fdb show br br-9de5381cdced
```

Cette commande affiche notamment les
entrées permanentes, les entrées multicast
et les adresses MAC apprises dynamiquement.

Pour afficher uniquement les entrées
dynamiques :

```bash
sudo bridge fdb show br br-9de5381cdced dynamic
```

Résultat :

```text
a6:30:2b:7f:86:96 dev veth74278b0 master br-9de5381cdced
02:b6:d8:ed:9c:2b dev vethc5e12ef master br-9de5381cdced
6a:4e:90:ec:4a:f7 dev veth05877b6 master br-9de5381cdced
```

**Interprétation :**

Le bridge a appris les adresses MAC
des trois conteneurs en examinant les
adresses MAC sources des trames reçues.

Il peut ainsi déterminer vers quelle
interface transmettre les trames dont
la destination est connue.

#### Vérifier les interfaces du bridge

```bash
sudo bridge link show master br-9de5381cdced
```

Extrait du résultat :

```text
43: veth74278b0 ... master br-9de5381cdced state forwarding
44: vethc5e12ef ... master br-9de5381cdced state forwarding
45: veth05877b6 ... master br-9de5381cdced state forwarding
```

Les trois interfaces sont dans l'état
forwarding et peuvent transmettre
des trames Ethernet.

#### Correspondance entre IP, MAC et veth

| Conteneur | Adresse IP | Adresse MAC | Interface hôte |
|---|---|---|---|
| client-app | 172.20.0.128 | a6:30:2b:7f:86:96 | veth74278b0 |
| web-app | 172.20.0.129 | 02:b6:d8:ed:9c:2b | vethc5e12ef |
| web-static | 172.20.0.10 | 6a:4e:90:ec:4a:f7 | veth05877b6 |

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 50, "rankSpacing": 70}}}%%
flowchart TD
    A["Bridge net-app<br/>br-9de5381cdced"]

    A --- B["veth74278b0"]
    A --- C["vethc5e12ef"]
    A --- D["veth05877b6"]

    B --- E["client-app<br/>172.20.0.128"]
    C --- F["web-app<br/>172.20.0.129"]
    D --- G["web-static<br/>172.20.0.10"]

    classDef bridge fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef veth fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534

    class A bridge
    class B,C,D veth
    class E,F,G container
```

#### Différence entre ARP et FDB

| Caractéristique | Table ARP | Table FDB |
|---|---|---|
| Association | IP vers MAC | MAC vers interface |
| Emplacement | Hôte ou conteneur | Bridge Linux |
| Commande | ip neigh | bridge fdb show |
| Rôle | Identifier la MAC de destination | Choisir le port de transmission |

!!! example "Exemple de communication"
    Lorsque client-app communique avec web-app :

    1. La table ARP permet d'identifier
       la MAC 02:b6:d8:ed:9c:2b.
    2. La trame Ethernet est envoyée
       vers le bridge.
    3. Le bridge consulte sa table FDB.
    4. La trame est transmise vers
       l'interface vethc5e12ef.
    5. Le conteneur web-app reçoit la trame.

### 8.6 Tester les communications HTTP

HTTP est un protocole de couche applicative.

Dans notre laboratoire, les serveurs Nginx
écoutent sur le port TCP 80.

#### Accéder à web-app

```bash
docker exec client-app wget -qO- http://172.20.0.129
```

Extrait du résultat :

```html
<title>Welcome to nginx!</title>
<h1>Welcome to nginx!</h1>
```

#### Accéder à web-static

```bash
docker exec client-app wget -qO- http://172.20.0.10
```

Extrait du résultat :

```html
<title>Welcome to nginx!</title>
<h1>Welcome to nginx!</h1>
```

Les deux serveurs HTTP sont accessibles
depuis client-app.

Les codes HTTP 200 sont confirmés
par les logs Nginx étudiés plus loin.

#### Comprendre les options de wget

| Option | Description |
|---|---|
| -q | Mode silencieux. |
| -O- | Écrire le contenu sur la sortie standard. |
| -S | Afficher les en-têtes de réponse HTTP. |
| -T | Définir un délai d'attente réseau. |

Pour afficher également les en-têtes HTTP :

```bash
docker exec client-app wget -S -O /dev/null http://172.20.0.129
```

#### Vérifier les ports en écoute

```bash
docker exec web-app netstat -lnt
```

Résultat :

```text
Proto Recv-Q Send-Q Local Address      Foreign Address  State
tcp        0      0 127.0.0.11:45777  0.0.0.0:*        LISTEN
tcp        0      0 0.0.0.0:80        0.0.0.0:*        LISTEN
tcp        0      0 :::80             :::*             LISTEN
```

**Interprétation des options :**

| Option | Description |
|---|---|
| -l | Afficher les sockets en écoute. |
| -n | Afficher les adresses et ports numériques. |
| -t | Afficher les sockets TCP. |

**Interprétation du résultat :**

| Adresse locale | Signification |
|---|---|
| 127.0.0.11:45777 | Socket interne associé au DNS Docker. |
| 0.0.0.0:80 | Écoute sur toutes les interfaces IPv4 du conteneur. |
| :::80 | Écoute sur les adresses IPv6 du conteneur. |
| LISTEN | Socket en attente de connexions. |

L'adresse 0.0.0.0:80 concerne les
interfaces du conteneur, et non celles
de l'hôte Docker.

!!! important "Publication des ports"
    Les conteneurs d'un même réseau
    peuvent accéder directement aux
    services des autres conteneurs.

    Il n'est pas nécessaire de publier
    le port avec l'option -p pour
    permettre cette communication.

```mermaid
flowchart LR
    A["client-app"] -->|TCP 80| B["web-app"]
    C["client-app"] -->|TCP 80| D["web-static"]

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef server fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C client
    class B,D server
```

### 8.7 Tester un port fermé

Effectuons une requête HTTP vers le
port TCP 81 de web-app.

```bash
docker exec client-app wget -T 3 -O- http://172.20.0.129:81
```

Résultat :

```text
Connecting to 172.20.0.129:81 (172.20.0.129:81)
wget: can't connect to remote host (172.20.0.129): Connection refused
```

La connexion TCP est refusée.

La commande netstat précédente confirme
qu'aucun service TCP n'écoute sur le
port 81 du conteneur.

Le problème ne provient donc pas ici
d'une absence générale de connectivité IP.

#### Comparaison des ports 80 et 81

```mermaid
flowchart LR
    A["client-app"] -->|TCP 80| B["HTTP 200 OK"]
    C["client-app"] -.->|TCP 81| D["Connection refused"]

    classDef client fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,C client
    class B success
    class D error

    linkStyle 0 stroke:#16a34a,stroke-width:2px
    linkStyle 1 stroke:#dc2626,stroke-width:2px
```

#### Comprendre les échanges TCP

Une connexion TCP normale commence par
un échange appelé Three-Way Handshake.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur TCP 80

    C->>S: SYN
    S-->>C: SYN-ACK
    C->>S: ACK
    C->>S: HTTP GET /
    S-->>C: HTTP 200 OK
```

Lorsqu'aucun service n'écoute sur le port,
le système répond généralement par un
segment TCP RST.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur TCP 81

    C->>S: SYN
    S-->>C: RST-ACK
    Note over C: Connection refused
```

Ces diagrammes illustrent le fonctionnement
habituel du protocole TCP.

Les segments TCP n'ont pas été capturés
directement dans notre laboratoire.

#### Interpréter les erreurs réseau

| Résultat | Interprétation |
|---|---|
| Ping réussi | Connectivité ICMP fonctionnelle. |
| HTTP 200 OK | Requête HTTP traitée avec succès. |
| Connection refused | Connexion refusée, souvent aucun service en écoute. |
| Connection timed out | Absence de réponse dans le délai imparti. |
| Bad address | Échec de résolution du nom. |

### 8.8 Tester la connectivité vers Internet

#### Vérifier la connectivité IP externe

```bash
docker exec client-app ping -c 4 1.1.1.1
```

Résultat :

```text
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 10.146/10.702/11.415 ms
```

Le conteneur dispose d'une connectivité
IPv4 vers Internet.

La latence moyenne est supérieure à celle
observée lors des communications internes.

#### Vérifier la résolution DNS externe

```bash
docker exec client-app nslookup example.com
```

Résultat :

```text
Server:         127.0.0.11
Address:        127.0.0.11:53

Non-authoritative answer:
Name:   example.com
Address: 172.66.147.243
Name:   example.com
Address: 104.20.23.154

Non-authoritative answer:
Name:   example.com
Address: 2606:4700:10::6814:179a
Name:   example.com
Address: 2606:4700:10::ac42:93f3
```

**Interprétation :**

- 127.0.0.11 correspond au DNS intégré
  de Docker.
- Les adresses IPv4 correspondent
  aux enregistrements DNS de type A.
- Les adresses IPv6 correspondent
  aux enregistrements DNS de type AAAA.
- Non-authoritative answer indique
  que le serveur interrogé n'est pas
  le serveur faisant autorité pour
  le domaine.

La présence d'enregistrements AAAA
ne garantit pas que le conteneur dispose
d'une connectivité IPv6 vers Internet.

Le fonctionnement du DNS intégré sera
approfondi dans la section suivante.

#### Vérifier la communication HTTP externe

```bash
docker exec client-app wget -qO- http://example.com
```

Extrait du résultat :

```html
<title>Example Domain</title>
```

La récupération de cette page confirme
le fonctionnement de la résolution DNS,
de la connexion TCP et des échanges HTTP
vers cette destination.

#### Examiner les options réseau

```bash
docker network inspect net-app --format '{{json .Options}}'
```

Résultat :

```json
{}
```

Cette sortie signifie qu'aucune option
spécifique du pilote réseau n'est
enregistrée dans ce champ.

Docker peut néanmoins appliquer les
valeurs par défaut du pilote bridge,
notamment le masquerading.

Dans une configuration bridge standard,
le trafic sortant utilise généralement
une traduction d'adresse source.

```mermaid
flowchart TD
    A["client-app<br/>172.20.0.128"]
    B["Passerelle net-app<br/>172.20.0.1"]
    C["Hôte Docker<br/>Masquerading"]
    D["Interface enp0s3<br/>192.168.1.139"]
    E["Routeur local"]
    F["Internet"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F

    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef network fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef nat fill:#fef3c7,stroke:#d97706,color:#92400e

    class A container
    class B,D,E,F network
    class C nat
```

!!! note "Vérification du NAT"
    Ce diagramme représente le fonctionnement
    standard du trafic sortant Docker.

    Les règles NAT n'ont pas été inspectées
    directement lors de cette manipulation.

### 8.9 Tester la communication entre réseaux distincts

Nous disposons de deux réseaux bridge
contenant des conteneurs actifs.

| Réseau | Sous-réseau | Conteneur de test |
|---|---|---|
| bridge | 172.17.0.0/16 | alpine-01 |
| net-app | 172.20.0.0/24 | client-app |

#### Depuis net-app vers bridge

```bash
docker exec client-app ping -c 4 -W 2 172.17.0.2
```

Résultat :

```text
4 packets transmitted, 0 packets received, 100% packet loss
```

#### Depuis bridge vers net-app

```bash
docker exec alpine-01 ping -c 4 -W 2 172.20.0.128
```

Résultat :

```text
4 packets transmitted, 0 packets received, 100% packet loss
```

Les communications ICMP directes échouent
dans les deux sens.

Ce comportement est cohérent avec
l'isolation standard des réseaux bridge
Docker.

```mermaid
flowchart LR
    A["client-app<br/>net-app"] -.->|ICMP bloqué| B["alpine-01<br/>bridge"]
    C["alpine-01<br/>bridge"] -.->|ICMP bloqué| D["client-app<br/>net-app"]

    classDef custom fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef default fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,D custom
    class B,C default

    linkStyle 0,1 stroke:#dc2626,stroke-width:2px
```

!!! warning "Routage et filtrage"
    L'hôte Docker dispose de routes vers
    les deux sous-réseaux.

    Cependant, la présence de routes ne
    garantit pas que le trafic entre
    ces réseaux est autorisé.

    Les règles de filtrage seront étudiées
    dans la section consacrée à l'isolation.

    Les tests réalisés ici concernent ICMP.
    Ils ne démontrent pas à eux seuls
    le blocage de tous les protocoles.

### 8.10 Analyser les logs des communications HTTP

Les logs applicatifs permettent de confirmer
qu'une requête a effectivement atteint
le serveur.

#### Consulter les logs de web-app

```bash
docker logs --tail 10 web-app
```

Extrait du résultat :

```text
172.20.0.128 - - [29/Nov/2026:20:26:27 +0000] "GET / HTTP/1.1" 200 896 "-" "Wget" "-"
```

#### Consulter les logs de web-static

```bash
docker logs --tail 10 web-static
```

Extrait du résultat :

```text
172.20.0.128 - - [29/Nov/2026:20:26:34 +0000] "GET / HTTP/1.1" 200 896 "-" "Wget" "-"
```

Les deux serveurs ont enregistré
une requête provenant de client-app.

#### Interpréter une ligne de log Nginx

| Champ | Valeur | Signification |
|---|---|---|
| Adresse source | 172.20.0.128 | Adresse IP de client-app. |
| Utilisateur | - | Aucun utilisateur authentifié indiqué. |
| Date | 29/Nov/2026 | Date de la requête. |
| Fuseau | +0000 | Heure UTC. |
| Méthode | GET | Demande de récupération d'une ressource. |
| Ressource | / | Page d'accueil du serveur. |
| Protocole | HTTP/1.1 | Version HTTP utilisée. |
| Statut | 200 | Requête traitée avec succès. |
| Taille | 896 | Nombre d'octets du corps de réponse envoyés. |
| Referer | - | Aucun référent indiqué. |
| User-Agent | Wget | Client HTTP utilisé. |
| X-Forwarded-For | - | Aucun en-tête correspondant enregistré. |

L'adresse IP source enregistrée par Nginx
correspond directement à celle du conteneur
client-app.

Cela est cohérent avec une communication
directe entre conteneurs du même réseau,
sans traduction d'adresse source nécessaire.

```mermaid
sequenceDiagram
    participant C as client-app
    participant N as Nginx
    participant L as Logs

    C->>N: GET / HTTP/1.1
    N-->>C: HTTP 200 OK
    N->>L: Enregistrement de la requête
```

### 8.11 Méthodologie de diagnostic réseau

Lorsqu'une application conteneurisée
n'est pas accessible, il est important
de procéder méthodiquement.

```mermaid
flowchart TD
    A["1. Vérifier les interfaces"]
    B["2. Vérifier les routes"]
    C["3. Tester la connectivité IP"]
    D["4. Vérifier ARP et FDB"]
    E["5. Vérifier le port TCP"]
    F["6. Tester HTTP"]
    G["7. Examiner les logs"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    classDef step fill:#dbeafe,stroke:#2563eb,color:#1e40af
    class A,B,C,D,E,F,G step
```

| Vérification | Commande |
|---|---|
| Interfaces | ip addr |
| Routage | ip route |
| Connectivité IP | ping |
| Table des voisins | ip neigh |
| Table MAC du bridge | bridge fdb show |
| Ports en écoute | netstat -lnt |
| Résolution DNS | nslookup |
| Communication HTTP | wget ou curl |
| Logs applicatifs | docker logs |
| Configuration Docker | docker network inspect |

Cette démarche permet de distinguer
un problème d'adressage, de routage,
de filtrage, de résolution DNS ou
de fonctionnement applicatif.

### 8.12 Conclusion

Les manipulations réalisées ont permis
de démontrer que :

- Les conteneurs d'un même réseau bridge
  peuvent communiquer directement.
- ARP associe les adresses IPv4 aux
  adresses MAC.
- La table FDB permet au bridge de
  sélectionner les interfaces de transmission.
- Un ping réussi ne garantit pas la
  disponibilité d'un service applicatif.
- La publication des ports n'est pas
  nécessaire pour les communications
  internes au même réseau.
- Les conteneurs du réseau net-app
  disposent d'un accès à Internet.
- Les communications ICMP directes entre
  les deux réseaux bridge testés échouent.
- Les logs applicatifs permettent de
  confirmer les communications HTTP.

