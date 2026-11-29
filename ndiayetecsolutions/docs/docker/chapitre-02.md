
# Chapitre 02 — Installation de Docker Engine

## 1. Objectifs du chapitre

Ce chapitre présente l'installation et la configuration
de Docker Engine sur Debian 13 (Trixie).

Les objectifs sont les suivants :

- Installer les prérequis.
- Configurer la clé GPG et le dépôt officiel Docker.
- Installer Docker Engine et ses composants.
- Vérifier le fonctionnement du service Docker.
- Configurer les droits utilisateur.
- Sécuriser le démarrage et le stockage Docker.
- Exécuter un premier conteneur.

## 2. Installation des prérequis

### 2.1 Actualisation de la liste des paquets

```bash
apt update
```

Cette commande actualise la liste des paquets disponibles
dans les dépôts APT sans mettre à niveau les logiciels
déjà installés.

### 2.2 Installation des paquets nécessaires

```bash
apt install -y ca-certificates curl
```

| Paquet | Rôle |
|---|---|
| `ca-certificates` | Permet de vérifier les certificats TLS des serveurs HTTPS. |
| `curl` | Permet de télécharger des fichiers, notamment la clé GPG officielle Docker. |

L'option `-y` accepte automatiquement les confirmations
d'installation.




## 3. Ajout de la clé GPG officielle Docker

La clé GPG permet à APT de vérifier l'authenticité
et l'intégrité des informations signées du dépôt Docker.

### 3.1 Création du répertoire des clés APT

```bash
install -m 0755 -d /etc/apt/keyrings
```

Cette commande crée le répertoire destiné aux clés
des dépôts supplémentaires avec les permissions `0755`.

### 3.2 Téléchargement de la clé officielle Docker

```bash
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```

| Option | Description |
|---|---|
| `-f` | Signale les erreurs HTTP. |
| `-s` | Active le mode silencieux. |
| `-S` | Affiche les erreurs. |
| `-L` | Suit les redirections. |
| `-o` | Définit le fichier de destination. |

### 3.3 Configuration des permissions

```bash
chmod a+r /etc/apt/keyrings/docker.asc
```

Cette commande permet notamment à APT de lire la clé GPG.

### 3.4 Vérification

```bash
ls -l /etc/apt/keyrings/docker.asc
head -n 5 /etc/apt/keyrings/docker.asc
```
Résultat des deux dernières commandes
````
root@docker-lab:/home/dev# ls -l /etc/apt/keyrings/docker.asc
-rw-r--r-- 1 root root 3817 24 nov.  22:32 /etc/apt/keyrings/docker.asc
root@docker-lab:/home/dev#
root@docker-lab:/home/dev# head -n 5 /etc/apt/keyrings/docker.asc
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQINBFit2ioBEADhWpZ8/wvZ6hUTiXOwQHXMAlaFHcPH9hAtr4F1y2+OYdbtMuth
lqqwp028AqyY+PRfVMtSYMbjuQuu5byyKR01BbqYhuS3jtqQmljZ/bJvXqnmiVXh
38UuLa+z077PxyxQhu5BbqntTPQMfiyqEiU+BKbq2WmANUKQf+1AmZY/IruOXbnq
````
Ces commandes permettent de vérifier la présence,
les permissions et le format apparent de la clé.




## 4. Configuration du dépôt officiel Docker

### 4.1 Ajout du dépôt

Nous configurons APT pour récupérer les paquets
officiels Docker destinés à Debian 13 (Trixie).

```bash
cat > /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: trixie
Components: stable
Architectures: amd64
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

| Paramètre | Description |
|---|---|
| `Types` | Dépôt de paquets binaires Debian. |
| `URIs` | Adresse officielle du dépôt Docker. |
| `Suites` | Nom de code de Debian 13 (Trixie). |
| `Components` | Canal stable de Docker. |
| `Architectures` | Architecture du serveur (amd64). |
| `Signed-By` | Clé utilisée pour vérifier la signature du dépôt. |

### 4.2 Vérification du dépôt

```bash
cat /etc/apt/sources.list.d/docker.sources
apt update
apt-cache policy docker-ce
```

Ces commandes permettent de vérifier la configuration
du dépôt et la disponibilité des paquets Docker.

!!! note "Dépôt officiel"
    L'utilisation du dépôt officiel Docker permet
    d'installer Docker Engine et de bénéficier de ses
    mises à jour via APT.




## 5. Installation de Docker Engine

### 5.1 Installation des composants Docker

```bash
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

| Paquet | Rôle |
|---|---|
| `docker-ce` | Moteur Docker permettant de gérer les images et les conteneurs. |
| `docker-ce-cli` | Interface en ligne de commande Docker. |
| `containerd.io` | Gestion de l'exécution et du cycle de vie des conteneurs. |
| `docker-buildx-plugin` | Construction avancée des images Docker. |
| `docker-compose-plugin` | Définition et gestion d'applications multiconteneurs. |

!!! warning "Attention"
    L'installation peut démarrer automatiquement les services Docker et containerd, créer des interfaces réseau et modifier les règles du pare-feu.

### 5.2 Vérification des versions installées

```bash
docker --version
docker compose version
docker buildx version
containerd --version
```

Ces commandes permettent de vérifier l'installation des différents composants.
Résultat
````
root@docker-lab:/home/dev# docker --version
Docker version 29.10.0, build fdd4b8e
root@docker-lab:/home/dev# docker compose version
Docker Compose version v5.8.0
root@docker-lab:/home/dev# docker buildx version
github.com/docker/buildx v0.39.1 334b63fe2bb0f0e89a8fd067704a0d113f57ec25
root@docker-lab:/home/dev# containerd --version
containerd containerd v2.4.2 b7a25261e029d68978bbf290df0a62fc819b3c51
````



## 6. Vérification du service Docker

### 6.1 Vérification de l'état des services

```bash
systemctl status docker --no-pager
systemctl is-active docker
systemctl is-active containerd
```

Les services Docker et containerd doivent être actifs.

### 6.2 Vérification du démarrage automatique

```bash
systemctl is-enabled docker
systemctl is-enabled containerd
```

Le résultat `enabled` indique que les services sont configurés pour démarrer automatiquement avec le système.

Si nécessaire, activer et démarrer les services :

```bash
systemctl enable --now containerd docker
```

### 6.3 Commandes d'administration du service Docker

| Commande | Description |
|---|---|
| `systemctl start docker` | Démarrer Docker. |
| `systemctl stop docker` | Arrêter Docker. |
| `systemctl restart docker` | Redémarrer Docker. |
| `systemctl status docker` | Consulter l'état du service. |
| `systemctl enable docker` | Activer le démarrage automatique. |
| `systemctl disable docker` | Désactiver le démarrage automatique. |
| `journalctl -u docker` | Consulter les journaux du service. |

Résultats que vous devez avoir si tout fonctionne bien
```
root@docker-lab:/home/dev# systemctl status docker --no-pager
● docker.service - Docker Application Container Engine
     Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-11-24 22:44:45 CET; 3min 41s ago
 Invocation: 951f336c55a74e9b9a68ad6885e7495d
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 1441 (dockerd)
      Tasks: 8
     Memory: 31.1M (peak: 33.1M)
        CPU: 1.004s
     CGroup: /system.slice/docker.service
             └─1441 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

nov. 24 22:44:44 docker-lab dockerd[1441]: time="2026-11-24T22:44:44.530773740+01:00" level=info msg="Restoring containers: start."
nov. 24 22:44:44 docker-lab dockerd[1441]: time="2026-11-24T22:44:44.611190971+01:00" level=info msg="Deleting nftables IPv4 rules" error="running nft: /dev/stdin:1:17-30: Error: Could not process rule: …^\n exit status 1"
nov. 24 22:44:44 docker-lab dockerd[1441]: time="2026-11-24T22:44:44.629026752+01:00" level=info msg="Deleting nftables IPv6 rules" error="running nft: /dev/stdin:1:18-31: Error: Could not process rule: …^\n exit status 1"
nov. 24 22:44:45 docker-lab dockerd[1441]: time="2026-11-24T22:44:45.231621999+01:00" level=info msg="Loading containers: done."
nov. 24 22:44:45 docker-lab dockerd[1441]: time="2026-11-24T22:44:45.243513302+01:00" level=info msg="Docker daemon" commit=06db173 containerd-snapshotter=true storage-driver=overlayfs version=29.10.0
nov. 24 22:44:45 docker-lab dockerd[1441]: time="2026-11-24T22:44:45.243729123+01:00" level=info msg="Initializing buildkit"
nov. 24 22:44:45 docker-lab dockerd[1441]: time="2026-11-24T22:44:45.631681756+01:00" level=info msg="Completed buildkit initialization"
nov. 24 22:44:45 docker-lab dockerd[1441]: time="2026-11-24T22:44:45.638447987+01:00" level=info msg="Daemon has completed initialization"
nov. 24 22:44:45 docker-lab dockerd[1441]: time="2026-11-24T22:44:45.638652713+01:00" level=info msg="API listen on /run/docker.sock"
nov. 24 22:44:45 docker-lab systemd[1]: Started docker.service - Docker Application Container Engine.
Hint: Some lines were ellipsized, use -l to show in full.
root@docker-lab:/home/dev# systemctl is-active docker
active
root@docker-lab:/home/dev# systemctl is-enabled docker
enabled
root@docker-lab:/home/dev# systemctl is-active containerd
active
root@docker-lab:/home/dev# systemctl is-enabled containerd
enabled
```


## 7. Configuration des droits utilisateur

Pour permettre à un utilisateur d'exécuter les commandes
Docker sans `sudo`, il faut l'ajouter au groupe `docker`.

### 7.1 Ajout de l'utilisateur au groupe Docker

```bash
usermod -aG docker dev
groups dev
```

L'option `-aG` permet d'ajouter un groupe secondaire
sans supprimer les groupes existants de l'utilisateur.

### 7.2 Vérification des droits

Se déconnecter puis se reconnecter pour appliquer
les nouveaux droits.

```bash
docker ps
```

Cette commande doit fonctionner sans utiliser `sudo`.

!!! warning "Sécurité"
    L'appartenance au groupe `docker` confère des
    privilèges équivalents à ceux de root.
    Seuls les utilisateurs de confiance doivent
    appartenir à ce groupe.




## 8. Vérification du stockage et sécurisation du démarrage

### 8.1 Vérification du stockage Docker et containerd

Vérifier le répertoire de stockage et le pilote utilisés par Docker :

```bash
docker info --format '{{.DockerRootDir}}'
docker info --format '{{.Driver}}'
```

Vérifier les systèmes de fichiers associés :

```bash
df -hT /var/lib/docker /var/lib/containerd
```

Vérifier les répertoires configurés dans containerd :

```bash
containerd config dump | grep -E '^(root|state) ='
```

#### Constat

| Composant | Répertoire | Stockage |
|---|---|---|
| Docker | `/var/lib/docker` | Volume LVM de 40 Go |
| Containerd | `/var/lib/containerd` | Partition système |
| État temporaire containerd | `/run/containerd` | Stockage temporaire |

!!! warning "Risque de saturation"
    Depuis Docker Engine 29, les nouvelles installations
    utilisent par défaut le stockage d'images containerd.

    Le montage LVM de `/var/lib/docker` ne suffit donc
    pas à protéger la partition système contre une saturation.

### 8.2 Configuration du stockage containerd

L'objectif est de déplacer le stockage persistant de
containerd vers le volume LVM dédié à Docker.

| Configuration | Répertoire |
|---|---|
| Avant migration | `/var/lib/containerd` |
| Après migration | `/var/lib/docker/containerd` |

#### 8.2.1 Vérifications avant migration

```bash
cat /etc/containerd/config.toml
du -sh /var/lib/containerd
docker ps -a
docker images
systemctl cat containerd
```

Ces vérifications permettent de consulter la configuration
existante, d'évaluer la quantité de données à migrer
et d'identifier les images et conteneurs présents.

Dans notre environnement :

- Aucun conteneur existant.
- Aucune image téléchargée.
- 96 Ko de données containerd à migrer.




#### 8.2.2 Migration du stockage containerd

**Arrêt des services**

```bash
systemctl stop docker.socket docker.service
systemctl stop containerd
systemctl is-active docker.socket docker.service containerd
```

**Vérification du montage LVM**

```bash
findmnt --mountpoint /var/lib/docker
```

Le volume LVM doit être monté avant de poursuivre.

**Copie des données containerd**

```bash
mkdir -p /var/lib/docker/containerd
cp -a /var/lib/containerd/. /var/lib/docker/containerd/
du -sh /var/lib/containerd /var/lib/docker/containerd
```

L'option `-a` permet de préserver les attributs,
les permissions et la structure des fichiers.

**Sauvegarde et modification de la configuration**

```bash
cp -a /etc/containerd/config.toml /etc/containerd/config.toml.bak

sed -i 's|^#root = "/var/lib/containerd"|root = "/var/lib/docker/containerd"|' /etc/containerd/config.toml
```

Le paramètre `root` définit le répertoire de stockage
persistant de containerd.

**Vérification de la configuration**

```bash
containerd config dump | grep -E '^(root|state) ='
df -hT /var/lib/docker /var/lib/docker/containerd
```

Configuration cible :

| Paramètre | Valeur |
|---|---|
| `root` | `/var/lib/docker/containerd` |
| `state` | `/run/containerd` |

!!! note "Précaution"
    Les données d'origine sont conservées jusqu'à
    la validation complète de la migration.

!!! warning "Démarrage des services"
    Ne pas redémarrer les services avant de configurer
    les dépendances systemd avec le montage LVM.




### 8.3 Sécurisation du démarrage avec systemd

L'objectif est d'empêcher Docker et containerd de
démarrer lorsque le volume LVM n'est pas monté.

#### 8.3.1 Configuration du service Docker

```bash
mkdir -p /etc/systemd/system/docker.service.d

cat > /etc/systemd/system/docker.service.d/override.conf <<'EOF'
[Unit]
RequiresMountsFor=/var/lib/docker
AssertPathIsMountPoint=/var/lib/docker
EOF
```

#### 8.3.2 Configuration du service containerd

```bash
mkdir -p /etc/systemd/system/containerd.service.d

cat > /etc/systemd/system/containerd.service.d/override.conf <<'EOF'
[Unit]
RequiresMountsFor=/var/lib/docker
AssertPathIsMountPoint=/var/lib/docker
EOF
```

| Directive | Description |
|---|---|
| `RequiresMountsFor` | Ajoute les dépendances nécessaires au montage du volume. |
| `AssertPathIsMountPoint` | Vérifie que le répertoire est un point de montage. |

#### 8.3.3 Rechargement et vérification

```bash
systemctl daemon-reload
systemctl cat docker.service | tail -n 5
systemctl cat containerd.service | tail -n 5
```

!!! tip "Bonne pratique"
    Utiliser des fichiers override permet de personnaliser
    les services systemd sans modifier les fichiers
    fournis par les paquets.




### 8.4 Redémarrage et validation des services

#### 8.4.1 Démarrage des services

```bash
systemctl start containerd
systemctl start docker.socket docker.service
systemctl is-active containerd docker
```

Les deux services doivent être actifs.

#### 8.4.2 Vérification du stockage

```bash
docker info --format '{{.DockerRootDir}}'
containerd config dump | grep -E '^(root|state) ='
df -hT /var/lib/docker /var/lib/docker/containerd
```

Docker et containerd doivent utiliser le même
volume logique LVM.

#### 8.4.3 Vérification du fonctionnement

```bash
docker ps
docker images
```

#### 8.4.4 Consultation des journaux

```bash
journalctl -u containerd -u docker -n 30 --no-pager
```

La consultation des journaux permet de détecter
d'éventuelles erreurs liées au démarrage des services.






### 8.5 Validation après redémarrage du serveur

Redémarrer le serveur afin de vérifier la persistance
du montage LVM et de la configuration des services.

```bash
reboot
```

Après reconnexion, vérifier le montage et les services :

```bash
uptime
findmnt --mountpoint /var/lib/docker
systemctl is-active docker containerd
systemctl is-enabled docker containerd
```

Vérifier les répertoires de stockage :

```bash
docker info --format '{{.DockerRootDir}}'
containerd config dump | grep -E '^(root|state) ='
df -hT /var/lib/docker /var/lib/docker/containerd
```

Vérifier les dépendances systemd :

```bash
systemctl show docker containerd -p RequiresMountsFor -p Requires -p After
```

#### Résultats attendus

- Montage automatique du volume LVM.
- Démarrage automatique de Docker et containerd.
- Stockage persistant des deux services sur le volume LVM.
- Présence des dépendances systemd liées au montage.




## 9. Exécution du premier conteneur hello-world

### 9.1 Lancement du conteneur

```bash
docker run hello-world
```

Cette commande permet de tester le bon fonctionnement
de Docker Engine.

Docker effectue les opérations suivantes :

1. Recherche de l'image en local.
2. Téléchargement depuis Docker Hub si elle est absente.
3. Création du conteneur.
4. Exécution du conteneur.
5. Affichage du message de confirmation puis arrêt.

Résultat 
```
root@docker-lab:~# docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
4f55086f7dd0: Pull complete
d5e71e642bf5: Download complete
Digest: sha256:1e4c05b897a751332ce85c7e9449da2d93514ea2dea6dbb0e2753c9e949b2bfa
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

### 9.2 Vérification du conteneur et de l'image

```bash
docker ps -a
docker images
```

Le conteneur `hello-world` doit présenter un état
`Exited (0)`, indiquant une exécution réussie.

### 9.3 Vérification du stockage

```bash
du -sh /var/lib/docker/containerd
df -hT /var/lib/docker
```

Ces commandes permettent de contrôler l'utilisation
du stockage après le téléchargement de l'image.

