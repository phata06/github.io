# Chapitre 01 — Préparation de l'environnement et stockage LVM pour Docker

## 1. Objectifs du chapitre

Ce chapitre présente la préparation d'un environnement
Debian 13 destiné à accueillir Docker Engine.

À la fin de ce chapitre, nous serons capables de :

- Préparer une machine virtuelle Debian.
- Identifier les disques disponibles.
- Comprendre le fonctionnement de LVM.
- Créer un PV, un VG et un LV.
- Formater et monter un volume logique.
- Configurer un montage persistant.
- Préparer un stockage dédié à Docker.

## 2. Présentation de l'environnement

### 2.1 Architecture du laboratoire

Le laboratoire repose sur une machine virtuelle
Debian 13 hébergée sur Oracle VirtualBox.

### 2.2 Caractéristiques de la VM

| Élément | Configuration |
|---|---|
| Nom | docker-lab |
| Système | Debian 13 |
| Disque système | /dev/sda — 25 Go |
| Disque Docker | /dev/sdb — 50 Go |
| Hyperviseur | VirtualBox |

## 3. Préparation du stockage Docker avec LVM

### 3.1 Pourquoi utiliser un disque dédié à Docker ?

Docker nécessite un espace de stockage pour conserver les images, les conteneurs, les volumes et les données associées.

Par défaut, Docker Engine utilise principalement `/var/lib/docker` pour ses données. Selon le moteur de stockage et la configuration de containerd, certaines données peuvent également être conservées dans `/var/lib/containerd`.

Dans ce laboratoire, nous allons préparer un disque dédié afin de séparer les données Docker du système d'exploitation Debian.

**Avantages :**

- Éviter que les données Docker saturent la partition système.
- Faciliter la gestion de l'espace disque.
- Permettre l'extension du stockage grâce à LVM.
- Simplifier les opérations de maintenance.

### 3.2 Architecture du laboratoire

| Élément | Configuration |
|---|---|
| Système | Debian 13 |
| Disque système | `/dev/sda` — 25 Go |
| Disque Docker | `/dev/sdb` — 50 Go |
| Physical Volume | `/dev/sdb` |
| Volume Group | `vg_docker` |
| Logical Volume | `lv_docker` — 40 Go |
| Système de fichiers | ext4 |
| Point de montage | `/var/lib/docker` |
| Espace libre LVM | Environ 10 Go |

### 3.3 Qu'est-ce qu'un point de montage ?

Un point de montage est un répertoire Linux permettant d'accéder aux fichiers stockés sur un système de fichiers.

Dans notre laboratoire, nous allons monter le volume logique `lv_docker` sur `/var/lib/docker`.

Ainsi, les données écrites dans ce répertoire seront enregistrées sur le volume logique dédié, et non directement sur la partition système Debian.

### 3.4 Identifier les disques disponibles

Avant toute manipulation, nous devons identifier les disques présents sur le serveur.

```bash
lsblk
```
#### Résultat de la commande `lsblk`

Après exécution de la commande :

```bash
lsblk
```

Nous obtenons le résultat suivant :

```text
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   25G  0 disk
├─sda1   8:1    0 23,7G  0 part /
├─sda2   8:2    0    1K  0 part
└─sda5   8:5    0  1,3G  0 part [SWAP]
sdb      8:16   0   50G  0 disk
sr0     11:0    1 1024M  1 rom
```

#### Analyse du résultat

La commande `lsblk` permet d'afficher les périphériques de stockage présents sur le serveur ainsi que leurs partitions et points de montage.

| Périphérique | Taille | Description |
|---|---|---|
| `/dev/sda` | 25 Go | Disque principal contenant Debian 13 |
| `/dev/sda1` | 23,7 Go | Partition système montée sur `/` |
| `/dev/sda2` | 1 Ko | Partition étendue servant de conteneur à la partition logique |
| `/dev/sda5` | 1,3 Go | Partition swap utilisée par Linux |
| `/dev/sdb` | 50 Go | Nouveau disque destiné au stockage Docker |
| `/dev/sr0` | 1024 Mo | Lecteur CD-ROM virtuel |

!!! info "Observation"
    Le disque `/dev/sdb` ne possède actuellement aucune partition visible et aucun point de montage.

    Nous allons utiliser ce disque pour créer notre infrastructure LVM :

    - **PV :** `/dev/sdb`
    - **VG :** `vg_docker`
    - **LV :** `lv_docker` (40 Go)
    - **Système de fichiers :** ext4
    - **Point de montage :** `/var/lib/docker`

!!! warning "Précaution"
    L'absence de partition visible dans `lsblk` ne garantit pas que le disque est vide. Avant de créer un volume physique LVM, nous vérifierons les signatures éventuellement présentes sur `/dev/sdb`.

Dans notre environnement, le disque `/dev/sda` héberge Debian, tandis que `/dev/sdb` est réservé au stockage Docker.

### 3.5 Vérifier le disque avant son utilisation

```bash
lsblk -f /dev/sdb
```

Cette commande permet d'identifier les systèmes de fichiers et les signatures détectées.

```bash
wipefs -n /dev/sdb
```

L'option `-n` permet d'afficher les signatures présentes sans les supprimer.

!!! warning "Précaution"
    Avant de créer un volume physique LVM, il est indispensable de vérifier que le disque sélectionné ne contient aucune donnée à conserver.

### 3.6 Vérifier les volumes LVM existants

```bash
apt install lvm2 -y
pvs
vgs
lvs
```

Ces commandes permettent de consulter respectivement les volumes physiques, les groupes de volumes et les volumes logiques.

Les étapes de création du stockage LVM seront documentées après validation de l'état initial du disque.
Résultat de la commande
```
root@docker-lab:/home/dev# pvs
root@docker-lab:/home/dev# vgs
root@docker-lab:/home/dev# lvs
```
Ce résultat montre que aucun volume physique n'est configuré.



## 4. Création du stockage LVM

### 4.1 Création du PV, VG et LV

```bash
pvcreate /dev/sdb
vgcreate vg_docker /dev/sdb
lvcreate -L 40G -n lv_docker vg_docker

```
Résultat des commandes
````
root@docker-lab:/home/dev# pvcreate /dev/sdb
  Physical volume "/dev/sdb" successfully created.
root@docker-lab:/home/dev# vgcreate vg_docker /dev/sdb
  Volume group "vg_docker" successfully created
root@docker-lab:/home/dev# lvcreate -L 40G -n lv_docker vg_docker
  Logical volume "lv_docker" created.
````

| Commande | Description |
|---|---|
| `pvcreate` | Initialise le disque en volume physique (PV). |
| `vgcreate` | Crée le groupe de volumes `vg_docker`. |
| `lvcreate` | Crée le volume logique `lv_docker` de 40 Go. |

!!! info "Réserve de stockage"
    Environ 10 Go restent disponibles dans le VG pour une future extension du volume logique.

### 4.2 Vérification

```bash
pvs
vgs
lvs
```
Résultat qu'on a après avoir créé les pv, vg, et lv

````
root@docker-lab:/home/dev# pvs
  PV         VG        Fmt  Attr PSize   PFree
  /dev/sdb   vg_docker lvm2 a--  <50,00g <10,00g
root@docker-lab:/home/dev# vgs
  VG        #PV #LV #SN Attr   VSize   VFree
  vg_docker   1   1   0 wz--n- <50,00g <10,00g
root@docker-lab:/home/dev# lvs
  LV        VG        Attr       LSize  Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lv_docker vg_docker -wi-a----- 40,00g

````
Ces commandes permettent de vérifier la création des différents composants LVM.



## 5. Formatage et montage du volume logique

### 5.1 Formatage en ext4

```bash
mkfs.ext4 /dev/vg_docker/lv_docker
```

Le formatage permet de créer un système de fichiers
ext4 sur le volume logique.

### 5.2 Création du point de montage

```bash
mkdir -p /var/lib/docker
```
Le répertoire /var/lib/docker est utilisé par Docker pour stocker ses données, notamment les volumes, les métadonnées et, selon le moteur de stockage utilisé, les images et les couches des conteneurs. L'utilisation d'un volume dédié facilite la gestion du stockage, la maintenance et le dépannage, tout en limitant le risque de saturation de la partition système.
### 5.3 Montage du volume logique

```bash
mount /dev/vg_docker/lv_docker /var/lib/docker
```

Ce montage permet de stocker les données de
`/var/lib/docker` sur un volume dédié, indépendamment
de la partition système.

### 5.4 Vérification

```bash
df -hT /var/lib/docker
lsblk -f
```

!!! warning "Montage temporaire"
    Le montage effectué avec la commande `mount`
    ne persiste pas après un redémarrage.
    Nous devons le déclarer dans `/etc/fstab`.



## 6. Configuration du montage permanent

Afin de conserver le montage après un redémarrage,
nous devons le déclarer dans `/etc/fstab`.

### 6.1 Récupération de l'UUID

```bash
blkid /dev/vg_docker/lv_docker
```
Resultat de la commande
````
/dev/vg_docker/lv_docker: UUID="e36bf3bc-8cde-4668-b45c-60440b545c1f" BLOCK_SIZE="4096" TYPE="ext4"
````

### 6.2 Configuration de fstab

```bash
cp -a /etc/fstab /etc/fstab.bak
nano /etc/fstab
```

Ajouter la ligne suivante avec l'UUID du volume :

```text
UUID=e36bf3bc-8cde-4668-b45c-60440b545c1f /var/lib/docker ext4 defaults 0 2
```

L'utilisation de l'UUID permet d'identifier le système
de fichiers indépendamment du nom du périphérique.

### 6.3 Vérification

```bash
systemctl daemon-reload
findmnt --verify
umount /var/lib/docker
mount -a
df -hT /var/lib/docker
```

Résultat de la dernière commande pour vérifier que le montage est bien fait 
````
root@docker-lab:/home/dev# df -hT /var/lib/docker
Sys. de fichiers                Type Taille Utilisé Dispo Uti% Monté sur
/dev/mapper/vg_docker-lv_docker ext4    40G    2,1M   38G   1% /var/lib/docker
````
Ces commandes permettent de vérifier la configuration
et le montage du volume logique.




## 7. Vérification finale et conclusion

### 7.1 Vérification après redémarrage

```bash
reboot
```

Après reconnexion au serveur :

```bash
findmnt /var/lib/docker
df -hT /var/lib/docker
```

Ces commandes permettent de vérifier la persistance
du montage après un redémarrage.

### 7.2 Conclusion

Nous avons préparé un environnement Debian 13 avec
un stockage LVM dédié à Docker.

| Composant | Configuration |
|---|---|
| Disque physique | `/dev/sdb` — 50 Go |
| Volume Group | `vg_docker` |
| Logical Volume | `lv_docker` — 40 Go |
| Système de fichiers | ext4 |
| Point de montage | `/var/lib/docker` |
| Réserve LVM | Environ 10 Go |

!!! success "Objectif du chapitre"
    Le stockage dédié est configuré.
    Nous pouvons passer à l'installation de Docker Engine.

!!! note "Stockage containerd"
    Selon la version et la configuration de Docker,
    certaines données peuvent être stockées dans
    `/var/lib/containerd`. Ce point sera vérifié
    lors du chapitre suivant.

