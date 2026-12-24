
# Chapitre 05 — Gestion des volumes et du stockage Docker

## 1. Objectifs du chapitre

À la fin de ce chapitre, vous serez capable de :

- Comprendre le fonctionnement du stockage Docker.
- Comprendre le rôle de la couche d'écriture des conteneurs.
- Distinguer le stockage éphémère du stockage persistant.
- Identifier les différents types de stockage Docker.
- Créer, lister et inspecter les volumes Docker.
- Comprendre la différence entre les volumes nommés et anonymes.
- Utiliser les options `-v` et `--mount`.
- Monter des volumes en lecture seule.
- Partager des données entre plusieurs conteneurs.
- Comprendre l'instruction `VOLUME` dans un Dockerfile.
- Identifier et supprimer les volumes inutilisés.
- Utiliser les Bind Mounts.
- Utiliser les montages tmpfs.
- Gérer les permissions et les droits d'accès.
- Sauvegarder, restaurer et migrer les données.
- Appliquer les bonnes pratiques de stockage en production.

### Prérequis

- Docker Engine installé et fonctionnel.
- Connaissance des commandes Docker de base.
- Connaissance des images et des conteneurs.
- Connaissance des commandes Linux de base.
- Notions fondamentales sur les systèmes de fichiers Linux.

### Environnement de travail

| Élément | Valeur |
|---|---|
| Serveur | zone-B24 |
| Système | Debian 13 |
| Moteur de conteneurisation | Docker Engine |
| Image de démonstration | alpine:latest |
| Gestionnaire de stockage | LVM |
| Groupe de volumes | vg_docker |
| Volume logique | lv_docker |
| Capacité du stockage Docker | 40 Go |
| Système de fichiers | ext4 |
| Répertoire de stockage Docker | /var/lib/docker |






## 2. Comprendre le stockage Docker

Docker utilise une architecture de stockage basée sur
des couches permettant de construire et d'exécuter
des conteneurs de manière efficace.

Lorsqu'un conteneur est créé à partir d'une image,
Docker ajoute une couche accessible en lecture et
en écriture au-dessus des couches de l'image.

### 2.1 Architecture du stockage d'un conteneur

Une image Docker est constituée de plusieurs couches
accessibles en lecture seule.

Lors de la création d'un conteneur, Docker ajoute
une couche supplémentaire appelée **Writable Layer**.

```mermaid
flowchart TD
    A["Conteneur Docker"]
    B["Writable Layer - Lecture / Écriture"]
    C["Couche image 3 - Lecture seule"]
    D["Couche image 2 - Lecture seule"]
    E["Couche image 1 - Lecture seule"]

    A --> B
    B --> C
    C --> D
    D --> E

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef writable fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef readonly fill:#fef3c7,stroke:#d97706,color:#92400e

    class A container
    class B writable
    class C,D,E readonly
```

### 2.2 Les couches de stockage

| Couche | Description |
|---|---|
| Image Layers | Couches immuables de l'image Docker. |
| Writable Layer | Couche d'écriture propre à chaque conteneur. |
| Volume | Espace de stockage indépendant de la couche d'écriture du conteneur. |

Les fichiers créés ou modifiés dans le système de fichiers
du conteneur, en dehors des montages, sont enregistrés
dans sa couche d'écriture.

Plusieurs conteneurs peuvent partager les mêmes couches
d'une image Docker, mais chaque conteneur possède
sa propre couche d'écriture.

### 2.3 Architecture de plusieurs conteneurs

```mermaid
flowchart TD
    A["Conteneur 1"]
    B["Conteneur 2"]
    C["Conteneur 3"]

    D["Writable Layer 1"]
    E["Writable Layer 2"]
    F["Writable Layer 3"]

    G["Image Docker - alpine:latest"]
    H["Couches en lecture seule"]

    A --> D
    B --> E
    C --> F

    D --> G
    E --> G
    F --> G

    G --> H

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef writable fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef image fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B,C container
    class D,E,F writable
    class G,H image
```

Cette architecture permet de :

- Réutiliser les couches d'une même image.
- Réduire la consommation d'espace disque.
- Isoler les modifications effectuées dans chaque conteneur.
- Créer rapidement de nouveaux conteneurs.

### 2.4 Cycle de vie des données

Les données enregistrées dans la couche d'écriture
sont directement liées au cycle de vie du conteneur.

| Opération | Conséquence sur la couche d'écriture |
|---|---|
| `docker stop` | Les données sont conservées. |
| `docker start` | Les données sont accessibles de nouveau. |
| `docker restart` | Les données sont conservées. |
| `docker rm` | La couche d'écriture est supprimée. |
| `docker run` | Une nouvelle couche d'écriture est créée. |

!!! warning "Attention"
    La suppression d'un conteneur entraîne la perte
    des données enregistrées dans sa couche d'écriture.

    Les données importantes doivent être stockées
    indépendamment du cycle de vie du conteneur.

### 2.5 Problématique du stockage persistant

Certaines applications nécessitent de conserver leurs
données après la suppression ou le remplacement
d'un conteneur.

C'est notamment le cas des applications suivantes :

| Application | Données à conserver |
|---|---|
| MySQL | Fichiers de bases de données |
| PostgreSQL | Fichiers de bases de données |
| Django | Fichiers utilisateurs et médias |
| Nginx | Configurations et contenus web |
| Grafana | Tableaux de bord et configurations |
| Prometheus | Métriques de supervision |

Docker fournit plusieurs mécanismes permettant
de répondre à ces besoins de stockage.


## 3. Comprendre le stockage éphémère des conteneurs

Dans cette section, nous allons observer le comportement
des données enregistrées dans la couche d'écriture
d'un conteneur Docker, sans utiliser de volume.

L'objectif est de comprendre ce qui arrive aux données
lorsqu'un conteneur est arrêté, redémarré, supprimé
ou recréé.

### 3.1 Création d'un premier conteneur

Nous utilisons l'image Alpine Linux pour réaliser
nos démonstrations.

```bash
docker run -dit --name stockage-test alpine:latest sh
```

| Option | Description |
|---|---|
| `-d` | Exécuter le conteneur en arrière-plan. |
| `-i` | Maintenir l'entrée standard ouverte. |
| `-t` | Allouer un pseudo-terminal. |
| `--name` | Attribuer un nom au conteneur. |
| `alpine:latest` | Image utilisée pour créer le conteneur. |
| `sh` | Shell exécuté dans le conteneur. |

Vérifier que le conteneur est en cours d'exécution :

```bash
docker ps
```

### 3.2 Création de données dans le conteneur

Accéder au conteneur :

```bash
docker exec -it stockage-test sh
```

Créer un répertoire et un fichier :

```bash
mkdir -p /data

echo "Bienvenue dans la formation docker" > /data/formation.txt
```

Afficher le contenu du fichier :

```bash
cat /data/formation.txt
```

Résultat :

```text
Bienvenue dans la formation docker
```

Quitter le conteneur :

```bash
exit
```

À ce stade, aucun volume n'a été monté dans le
conteneur.

Le fichier `formation.txt` est donc enregistré
dans la couche d'écriture du conteneur.

```mermaid
flowchart TD
    A["Conteneur stockage-test"]

    subgraph B["Writable Layer"]
        C["/data/formation.txt"]
        D["Bienvenue dans la formation docker"]
        C --> D
    end

    E["Image alpine:latest - Lecture seule"]

    A --> B
    B --> E

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef writable fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef image fill:#fef3c7,stroke:#d97706,color:#92400e

    class A container
    class C,D writable
    class E image
```

### 3.3 Observer les modifications avec docker diff

La commande `docker diff` permet d'identifier les
modifications apportées au système de fichiers
d'un conteneur depuis sa création.

```bash
docker diff stockage-test
```

Résultat obtenu :

```text
A /data
A /data/formation.txt
C /root
A /root/.ash_history
```

#### Signification des indicateurs

| Indicateur | Signification | Description |
|---|---|---|
| `A` | Added | Fichier ou répertoire ajouté. |
| `C` | Changed | Fichier ou répertoire modifié. |
| `D` | Deleted | Fichier ou répertoire supprimé. |

#### Interprétation du résultat

| Modification | Explication |
|---|---|
| `A /data` | Création du répertoire `/data`. |
| `A /data/formation.txt` | Création du fichier `formation.txt`. |
| `C /root` | Modification du répertoire personnel de root. |
| `A /root/.ash_history` | Création de l'historique du shell Alpine. |

!!! info "À retenir"
    La commande `docker diff` permet d'observer les
    modifications du système de fichiers du conteneur.

    Elle ne permet pas de suivre les modifications
    effectuées dans le contenu des volumes montés.

### 3.4 Isolation des données entre plusieurs conteneurs

Créons un deuxième conteneur à partir de la même image.

```bash
docker run -dit --name stockage-test2 alpine:latest sh
```

Créons un fichier portant le même nom, mais contenant
des données différentes.

```bash
docker exec -it stockage-test2 sh
```

```bash
mkdir -p /data

echo "Formation docker" > /data/formation.txt

exit
```

Vérifions le contenu des fichiers dans les deux
conteneurs.

#### Premier conteneur

```bash
docker exec stockage-test cat /data/formation.txt
```

Résultat :

```text
Bienvenue dans la formation docker
```

#### Deuxième conteneur

```bash
docker exec stockage-test2 cat /data/formation.txt
```

Résultat :

```text
Formation docker
```

Les deux conteneurs utilisent la même image Docker
et possèdent un fichier portant le même nom.

Cependant, leurs contenus sont différents.

#### Architecture du stockage

```mermaid
flowchart TD
    A["stockage-test"]
    B["stockage-test2"]

    subgraph C["Writable Layer 1"]
        E["/data/formation.txt"]
        F["Bienvenue dans la formation docker"]
        E --> F
    end

    subgraph D["Writable Layer 2"]
        G["/data/formation.txt"]
        H["Formation docker"]
        G --> H
    end

    I["Image alpine:latest - Lecture seule"]

    A --> C
    B --> D

    C --> I
    D --> I

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef writable fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef image fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B container
    class E,F,G,H writable
    class I image
```

!!! success "Observation"
    Chaque conteneur possède sa propre couche
    d'écriture.

    Une modification effectuée dans un conteneur
    n'affecte ni les autres conteneurs ni les couches
    de l'image d'origine.

### 3.5 Arrêt et redémarrage d'un conteneur

Arrêtons le premier conteneur.

```bash
docker stop stockage-test
```

Vérifions son état :

```bash
docker ps -a
```

Le conteneur apparaît avec le statut `Exited`.

Redémarrons le même conteneur :

```bash
docker start stockage-test
```

Vérifions si le fichier existe toujours :

```bash
docker exec stockage-test cat /data/formation.txt
```

Résultat obtenu :

```text
Bienvenue dans la formation docker
```

#### Interprétation

L'arrêt d'un conteneur ne supprime pas sa couche
d'écriture.

Lors du redémarrage, Docker réutilise le même
conteneur et son système de fichiers.

```mermaid
flowchart LR
    A["Conteneur en cours d'exécution"]
    B["Conteneur arrêté"]
    C["Conteneur redémarré"]
    D["Données conservées"]

    A -->|docker stop| B
    B -->|docker start| C
    C --> D

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef stopped fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C container
    class B stopped
    class D data
```

### 3.6 Suppression et recréation d'un conteneur

Identifions le conteneur avant sa suppression :

```bash
docker inspect stockage-test --format '{{.Id}}'
```

Arrêtons puis supprimons le conteneur :

```bash
docker stop stockage-test

docker rm stockage-test
```

Créons un nouveau conteneur avec le même nom
et la même image.

```bash
docker run -dit --name stockage-test alpine:latest sh
```

Vérifions si les anciennes données sont disponibles :

```bash
docker exec stockage-test cat /data/formation.txt
```

Résultat obtenu :

```text
cat: can't open '/data/formation.txt': No such file or directory
```

#### Comparaison des identifiants

Lors de notre démonstration, nous avons obtenu
les identifiants suivants :

| Conteneur | Identifiant court |
|---|---|
| Conteneur initial | `458bf59a69c7` |
| Nouveau conteneur | `90c371b9e827` |

Bien que les deux conteneurs portent le même nom,
leurs identifiants sont différents.

Docker a créé un nouveau conteneur avec une
nouvelle couche d'écriture.

#### Architecture de la suppression

```mermaid
flowchart TD
    A["Ancien conteneur stockage-test"]
    B["Ancienne Writable Layer"]
    C["/data/formation.txt"]

    D["docker rm"]
    E["Conteneur et couche d'écriture supprimés"]

    F["docker run"]
    G["Nouveau conteneur stockage-test"]
    H["Nouvelle Writable Layer"]
    I["Image alpine:latest"]

    A --> B
    B --> C

    A --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef deleted fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef writable fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef image fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,G container
    class B,C,D,E deleted
    class H writable
    class I image
```

!!! danger "Perte des données"
    La suppression d'un conteneur entraîne la
    suppression de sa couche d'écriture.

    Recréer un conteneur avec le même nom et la même
    image ne permet pas de récupérer les anciennes
    données enregistrées dans cette couche.

### 3.7 Synthèse des opérations

| Opération | Conteneur conservé | Données de la couche d'écriture conservées |
|---|---|---|
| `docker stop` | Oui | Oui |
| `docker start` | Oui | Oui |
| `docker restart` | Oui | Oui |
| `docker rm` | Non | Non |
| `docker run` | Nouveau conteneur | Non, pour les anciennes données |

### 3.8 Commandes à retenir

| Commande | Description |
|---|---|
| `docker run` | Créer et démarrer un conteneur. |
| `docker exec` | Exécuter une commande dans un conteneur actif. |
| `docker diff` | Observer les modifications du système de fichiers. |
| `docker inspect` | Consulter les informations détaillées d'un conteneur. |
| `docker stop` | Arrêter un conteneur. |
| `docker start` | Démarrer un conteneur existant. |
| `docker rm` | Supprimer un conteneur. |
| `docker ps -a` | Lister tous les conteneurs. |

### 3.9 Conclusion

Cette démonstration nous a permis de constater que :

- Chaque conteneur possède sa propre couche d'écriture.
- Plusieurs conteneurs peuvent utiliser la même image.
- Les modifications sont isolées entre les conteneurs.
- L'arrêt d'un conteneur ne supprime pas ses données.
- Le redémarrage permet de retrouver les données.
- La suppression du conteneur supprime sa couche d'écriture.
- La recréation d'un conteneur ne restaure pas les anciennes données.

!!! tip "Bonne pratique"
    Un conteneur doit pouvoir être remplacé sans
    entraîner la perte des données importantes
    de l'application.

    Pour répondre à cette problématique, Docker
    propose des mécanismes de stockage indépendants
    de la couche d'écriture du conteneur.




## 4. Les différents types de stockage Docker

Dans la section précédente, nous avons constaté que
les données enregistrées dans la couche d'écriture
d'un conteneur sont perdues lorsque celui-ci est
supprimé.

Pour répondre aux différents besoins de stockage
des applications, Docker propose trois principaux
mécanismes de montage :

- Les volumes (Volumes).
- Les montages de fichiers ou de répertoires (Bind Mounts).
- Les montages temporaires en mémoire (tmpfs).

### 4.1 Architecture générale du stockage Docker

```mermaid
flowchart TD
    subgraph HOST["Serveur hôte Linux"]
        subgraph CT["Conteneur Docker"]
            A["Application"]
            B["/data"]
            C["/config"]
            D["/cache"]
            E["Writable Layer"]

            A --> B
            A --> C
            A --> D
            A --> E
        end

        F["Volume Docker"]
        G["Répertoire de l'hôte"]
        H["Mémoire RAM"]

        B --> F
        C --> G
        D --> H
    end

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef writable fill:#f1f5f9,stroke:#64748b,color:#334155

    class A,B,C,D container
    class F volume
    class G bind
    class H memory
    class E writable
```

Les volumes, les Bind Mounts et les montages tmpfs
permettent de stocker des données en dehors de la
couche d'écriture du conteneur.

Cependant, ils ne possèdent pas tous les mêmes
caractéristiques de persistance et de gestion.

### 4.2 Les volumes Docker (Volumes)

Un volume Docker est un espace de stockage dont
le cycle de vie est géré par Docker.

Avec le driver `local` et la configuration standard
de Docker sous Linux, les volumes sont généralement
stockés dans le répertoire suivant :

```text
/var/lib/docker/volumes/
```

Chaque volume peut être monté dans un ou plusieurs
conteneurs.

#### Architecture d'un volume Docker

```mermaid
flowchart TD
    subgraph CT["Conteneur Docker"]
        A["Application"]
        B["/data"]
        A --> B
    end

    subgraph HOST["Stockage du serveur hôte"]
        C["Volume vol-formation"]
        D["/var/lib/docker/volumes/vol-formation/_data"]
        E["formation.txt"]

        C --> D
        D --> E
    end

    B <-->|Lecture / Écriture| C

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B container
    class C,D,E volume
```

#### Exemple d'utilisation

Créer un volume :

```bash
docker volume create vol-formation
```

Monter le volume dans un conteneur :

```bash
docker run -dit \
    --name stockage-vol1 \
    -v vol-formation:/data \
    alpine:latest sh
```

Dans cet exemple :

| Élément | Description |
|---|---|
| `vol-formation` | Nom du volume Docker. |
| `/data` | Point de montage dans le conteneur. |
| `-v` | Option permettant de déclarer un montage. |
| `alpine:latest` | Image utilisée pour créer le conteneur. |

#### Caractéristiques des volumes

- Création et gestion par Docker.
- Persistance indépendante du cycle de vie du conteneur.
- Possibilité de partage entre plusieurs conteneurs.
- Possibilité de montage en lecture seule.
- Possibilité de sauvegarde et de restauration.
- Prise en charge de différents drivers de stockage.

#### Cas d'utilisation

| Application | Données stockées |
|---|---|
| MySQL | Fichiers de bases de données. |
| PostgreSQL | Fichiers de bases de données. |
| Grafana | Base interne et données applicatives. |
| Prometheus | Métriques de supervision. |
| Jenkins | Configuration et données de travail. |
| Nextcloud | Données utilisateurs. |

!!! tip "Recommandation"
    Les volumes Docker constituent généralement
    la solution recommandée pour conserver les
    données persistantes générées par les applications
    conteneurisées.

### 4.3 Les Bind Mounts

Un Bind Mount permet de monter directement un
fichier ou un répertoire du serveur hôte dans
un conteneur.

Contrairement aux volumes Docker, le chemin
source est explicitement défini sur le serveur
hôte.

Docker ne gère pas le cycle de vie des fichiers
et répertoires sources.

#### Architecture d'un Bind Mount

```mermaid
flowchart TD
    subgraph CT["Conteneur Docker"]
        A["Application Nginx"]
        B["/usr/share/nginx/html"]
        A --> B
    end

    subgraph HOST["Serveur hôte"]
        C["/srv/formation-docker/html"]
        D["index.html"]
        C --> D
    end

    B <-->|Bind Mount| C

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B container
    class C,D bind
```

#### Exemple d'utilisation

Créer un répertoire sur le serveur hôte :

```bash
sudo mkdir -p /srv/formation-docker/html
```

Créer une page HTML :

```bash
echo "<h1>Formation Docker</h1>" | \
    sudo tee /srv/formation-docker/html/index.html
```

Monter le répertoire dans un conteneur Nginx :

```bash
docker run -d \
    --name nginx-bind \
    -p 8080:80 \
    -v /srv/formation-docker/html:/usr/share/nginx/html:ro \
    nginx:alpine
```

| Élément | Description |
|---|---|
| `/srv/formation-docker/html` | Répertoire source sur le serveur hôte. |
| `/usr/share/nginx/html` | Répertoire de destination dans le conteneur. |
| `ro` | Montage en lecture seule. |
| `8080:80` | Publication du port HTTP. |

Le conteneur accède directement aux fichiers
présents dans le répertoire du serveur hôte.

Une modification du fichier `index.html` depuis
le serveur hôte devient visible dans le conteneur.

#### Caractéristiques des Bind Mounts

- Accès direct aux fichiers du serveur hôte.
- Dépendance au chemin source sur le serveur.
- Modification possible depuis le serveur hôte.
- Partage possible entre plusieurs conteneurs.
- Possibilité de montage en lecture seule.
- Persistance indépendante du cycle de vie du conteneur.

#### Cas d'utilisation

| Cas d'utilisation | Exemple |
|---|---|
| Développement | Monter le code source d'une application Django. |
| Configuration | Monter un fichier `nginx.conf`. |
| Contenu web | Monter des fichiers HTML. |
| Scripts | Monter des scripts d'administration. |
| Certificats TLS | Monter des certificats en lecture seule. |

!!! warning "Sécurité"
    Un Bind Mount accessible en écriture permet
    au conteneur de modifier les fichiers du serveur
    hôte, sous réserve des permissions applicables.

    Il est recommandé de limiter les répertoires
    montés et d'utiliser le mode lecture seule
    lorsque l'application n'a pas besoin d'écrire.

### 4.4 Les montages tmpfs

Un montage tmpfs permet de stocker temporairement
des données principalement dans la mémoire vive
du serveur hôte.

Contrairement aux volumes et aux Bind Mounts,
les données d'un montage tmpfs ne sont pas
conservées lorsque le conteneur est arrêté.

#### Architecture d'un montage tmpfs

```mermaid
flowchart TD
    subgraph CT["Conteneur Docker"]
        A["Application"]
        B["/cache"]
        A --> B
    end

    subgraph HOST["Serveur hôte Linux"]
        C["Mémoire RAM"]
        D["Données temporaires"]
        C --> D
    end

    B <-->|tmpfs| C

    E["Arrêt du conteneur"]
    F["Données du montage perdues"]

    E --> F

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef deleted fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,B container
    class C,D memory
    class E,F deleted
```

#### Exemple d'utilisation

Créer un conteneur avec un montage tmpfs :

```bash
docker run -dit \
    --name stockage-tmpfs \
    --tmpfs /cache:rw,size=64m \
    alpine:latest sh
```

| Option | Description |
|---|---|
| `--tmpfs` | Créer un montage temporaire en mémoire. |
| `/cache` | Point de montage dans le conteneur. |
| `rw` | Autoriser la lecture et l'écriture. |
| `size=64m` | Limiter la taille du montage à 64 Mio. |

#### Caractéristiques des montages tmpfs

- Stockage temporaire principalement en mémoire vive.
- Absence de persistance après l'arrêt du conteneur.
- Taille maximale configurable.
- Accès rapide aux données temporaires.
- Montage propre au conteneur.
- Disponible pour les conteneurs Linux.

#### Cas d'utilisation

| Cas d'utilisation | Description |
|---|---|
| Cache temporaire | Stocker des données recalculables. |
| Fichiers temporaires | Stocker des fichiers intermédiaires. |
| Traitements applicatifs | Manipuler des données non persistantes. |
| Données de session temporaires | Stocker des sessions pouvant être perdues. |

!!! warning "Consommation mémoire"
    Un montage tmpfs consomme des ressources mémoire
    sur le serveur hôte.

    Il est recommandé de définir une taille maximale
    afin de limiter les risques de saturation.

!!! note "Mémoire et swap"
    Selon la configuration du système Linux, les
    données d'un montage tmpfs peuvent être déplacées
    vers l'espace swap.

    Un montage tmpfs ne garantit donc pas à lui seul
    qu'aucune donnée ne sera écrite sur disque.

### 4.5 Comparaison des mécanismes de stockage

| Caractéristique | Volume | Bind Mount | tmpfs |
|---|---|---|---|
| Persistance après arrêt | Oui | Oui | Non |
| Persistance après suppression du conteneur | Oui, sauf suppression du volume | Oui | Non |
| Gestion du stockage par Docker | Oui | Non | Montage uniquement |
| Emplacement | Géré par Docker | Chemin du serveur hôte | Mémoire / swap |
| Partage entre conteneurs | Oui | Oui | Non |
| Lecture seule | Oui | Oui | Oui |
| Dépendance à un chemin hôte explicite | Non, en usage standard | Oui | Non |
| Sauvegarde possible | Oui | Oui | Pas directement après arrêt |
| Usage principal | Données persistantes | Configuration et développement | Données temporaires |

### 4.6 Choisir le bon mécanisme de stockage

Le choix du mécanisme de stockage dépend
principalement de la nature des données et
des besoins de l'application.

```mermaid
flowchart TD
    A["Besoin de stockage"]
    B{"Les données doivent-elles persister ?"}
    C{"Faut-il accéder directement à un chemin de l'hôte ?"}
    D["Volume Docker"]
    E["Bind Mount"]
    F{"Stockage temporaire en mémoire souhaité ?"}
    G["tmpfs"]
    H["Writable Layer si adaptée"]

    A --> B
    B -->|Oui| C
    B -->|Non| F

    C -->|Non| D
    C -->|Oui| E

    F -->|Oui| G
    F -->|Non| H

    classDef decision fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A,B,C,F decision
    class D volume
    class E bind
    class G memory
```

#### Exemples de choix en environnement professionnel

| Besoin | Solution recommandée |
|---|---|
| Conserver les données PostgreSQL | Volume |
| Conserver les données MySQL | Volume |
| Développer une application Django | Bind Mount |
| Monter une configuration Nginx | Bind Mount en lecture seule |
| Monter des certificats TLS | Bind Mount en lecture seule |
| Stocker un cache temporaire | tmpfs |
| Stocker des fichiers intermédiaires en mémoire | tmpfs |
| Conserver les données Grafana | Volume |

### 4.7 Syntaxes des commandes de montage

Docker propose plusieurs options pour déclarer
les montages lors de la création d'un conteneur.

#### Montage d'un volume

Avec l'option `-v` :

```bash
-v vol-formation:/data
```

Avec l'option `--mount` :

```bash
--mount type=volume,source=vol-formation,target=/data
```

#### Montage d'un Bind Mount

Avec l'option `-v` :

```bash
-v /srv/application:/data
```

Avec l'option `--mount` :

```bash
--mount type=bind,source=/srv/application,target=/data
```

#### Montage tmpfs

Avec l'option `--tmpfs` :

```bash
--tmpfs /cache:rw,size=64m
```

Avec l'option `--mount` :

```bash
--mount type=tmpfs,target=/cache,tmpfs-size=67108864
```

Nous étudierons ces différentes syntaxes plus
en détail dans les sections suivantes.

### 4.8 Conclusion

Docker propose plusieurs mécanismes permettant
de dissocier le stockage des données de la
couche d'écriture des conteneurs.

Les principales différences sont les suivantes :

- Les volumes sont gérés par Docker et adaptés
  aux données persistantes des applications.
- Les Bind Mounts permettent d'accéder directement
  aux fichiers et répertoires du serveur hôte.
- Les montages tmpfs permettent de stocker des
  données temporaires principalement en mémoire.
- Le choix du stockage dépend des besoins de
  persistance, de sécurité et de portabilité.

!!! success "À retenir"
    Une architecture Docker bien conçue doit
    permettre de remplacer les conteneurs sans
    perdre les données importantes des applications.

    Les volumes Docker constituent généralement
    le premier choix pour le stockage persistant
    des données applicatives.




## 4. Les différents types de stockage Docker

Dans la section précédente, nous avons constaté que
les données enregistrées dans la couche d'écriture
d'un conteneur sont perdues lorsque celui-ci est
supprimé.

Pour répondre aux différents besoins de stockage
des applications, Docker propose trois principaux
mécanismes de montage :

- Les volumes (Volumes).
- Les montages de fichiers ou de répertoires (Bind Mounts).
- Les montages temporaires en mémoire (tmpfs).

### 4.1 Architecture générale du stockage Docker

```mermaid
flowchart TD
    subgraph HOST["Serveur hôte Linux"]
        subgraph CT["Conteneur Docker"]
            A["Application"]
            B["/data"]
            C["/config"]
            D["/cache"]
            E["Writable Layer"]

            A --> B
            A --> C
            A --> D
            A --> E
        end

        F["Volume Docker"]
        G["Répertoire de l'hôte"]
        H["Mémoire RAM"]

        B --> F
        C --> G
        D --> H
    end

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef writable fill:#f1f5f9,stroke:#64748b,color:#334155

    class A,B,C,D container
    class F volume
    class G bind
    class H memory
    class E writable
```

Les volumes, les Bind Mounts et les montages tmpfs
permettent de stocker des données en dehors de la
couche d'écriture du conteneur.

Cependant, ils ne possèdent pas tous les mêmes
caractéristiques de persistance et de gestion.

### 4.2 Les volumes Docker (Volumes)

Un volume Docker est un espace de stockage dont
le cycle de vie est géré par Docker.

Avec le driver `local` et la configuration standard
de Docker sous Linux, les volumes sont généralement
stockés dans le répertoire suivant :

```text
/var/lib/docker/volumes/
```

Chaque volume peut être monté dans un ou plusieurs
conteneurs.

#### Architecture d'un volume Docker

```mermaid
flowchart TD
    subgraph CT["Conteneur Docker"]
        A["Application"]
        B["/data"]
        A --> B
    end

    subgraph HOST["Stockage du serveur hôte"]
        C["Volume vol-formation"]
        D["/var/lib/docker/volumes/vol-formation/_data"]
        E["formation.txt"]

        C --> D
        D --> E
    end

    B <-->|Lecture / Écriture| C

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B container
    class C,D,E volume
```

#### Exemple d'utilisation

Créer un volume :

```bash
docker volume create vol-formation
```

Monter le volume dans un conteneur :

```bash
docker run -dit \
    --name stockage-vol1 \
    -v vol-formation:/data \
    alpine:latest sh
```

Dans cet exemple :

| Élément | Description |
|---|---|
| `vol-formation` | Nom du volume Docker. |
| `/data` | Point de montage dans le conteneur. |
| `-v` | Option permettant de déclarer un montage. |
| `alpine:latest` | Image utilisée pour créer le conteneur. |

#### Caractéristiques des volumes

- Création et gestion par Docker.
- Persistance indépendante du cycle de vie du conteneur.
- Possibilité de partage entre plusieurs conteneurs.
- Possibilité de montage en lecture seule.
- Possibilité de sauvegarde et de restauration.
- Prise en charge de différents drivers de stockage.

#### Cas d'utilisation

| Application | Données stockées |
|---|---|
| MySQL | Fichiers de bases de données. |
| PostgreSQL | Fichiers de bases de données. |
| Grafana | Base interne et données applicatives. |
| Prometheus | Métriques de supervision. |
| Jenkins | Configuration et données de travail. |
| Nextcloud | Données utilisateurs. |

!!! tip "Recommandation"
    Les volumes Docker constituent généralement
    la solution recommandée pour conserver les
    données persistantes générées par les applications
    conteneurisées.

### 4.3 Les Bind Mounts

Un Bind Mount permet de monter directement un
fichier ou un répertoire du serveur hôte dans
un conteneur.

Contrairement aux volumes Docker, le chemin
source est explicitement défini sur le serveur
hôte.

Docker ne gère pas le cycle de vie des fichiers
et répertoires sources.

#### Architecture d'un Bind Mount

```mermaid
flowchart TD
    subgraph CT["Conteneur Docker"]
        A["Application Nginx"]
        B["/usr/share/nginx/html"]
        A --> B
    end

    subgraph HOST["Serveur hôte"]
        C["/srv/formation-docker/html"]
        D["index.html"]
        C --> D
    end

    B <-->|Bind Mount| C

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B container
    class C,D bind
```

#### Exemple d'utilisation

Créer un répertoire sur le serveur hôte :

```bash
sudo mkdir -p /srv/formation-docker/html
```

Créer une page HTML :

```bash
echo "<h1>Formation Docker</h1>" | \
    sudo tee /srv/formation-docker/html/index.html
```

Monter le répertoire dans un conteneur Nginx :

```bash
docker run -d \
    --name nginx-bind \
    -p 8080:80 \
    -v /srv/formation-docker/html:/usr/share/nginx/html:ro \
    nginx:alpine
```

| Élément | Description |
|---|---|
| `/srv/formation-docker/html` | Répertoire source sur le serveur hôte. |
| `/usr/share/nginx/html` | Répertoire de destination dans le conteneur. |
| `ro` | Montage en lecture seule. |
| `8080:80` | Publication du port HTTP. |

Le conteneur accède directement aux fichiers
présents dans le répertoire du serveur hôte.

Une modification du fichier `index.html` depuis
le serveur hôte devient visible dans le conteneur.

#### Caractéristiques des Bind Mounts

- Accès direct aux fichiers du serveur hôte.
- Dépendance au chemin source sur le serveur.
- Modification possible depuis le serveur hôte.
- Partage possible entre plusieurs conteneurs.
- Possibilité de montage en lecture seule.
- Persistance indépendante du cycle de vie du conteneur.

#### Cas d'utilisation

| Cas d'utilisation | Exemple |
|---|---|
| Développement | Monter le code source d'une application Django. |
| Configuration | Monter un fichier `nginx.conf`. |
| Contenu web | Monter des fichiers HTML. |
| Scripts | Monter des scripts d'administration. |
| Certificats TLS | Monter des certificats en lecture seule. |

!!! warning "Sécurité"
    Un Bind Mount accessible en écriture permet
    au conteneur de modifier les fichiers du serveur
    hôte, sous réserve des permissions applicables.

    Il est recommandé de limiter les répertoires
    montés et d'utiliser le mode lecture seule
    lorsque l'application n'a pas besoin d'écrire.

### 4.4 Les montages tmpfs

Un montage tmpfs permet de stocker temporairement
des données principalement dans la mémoire vive
du serveur hôte.

Contrairement aux volumes et aux Bind Mounts,
les données d'un montage tmpfs ne sont pas
conservées lorsque le conteneur est arrêté.

#### Architecture d'un montage tmpfs

```mermaid
flowchart TD
    subgraph CT["Conteneur Docker"]
        A["Application"]
        B["/cache"]
        A --> B
    end

    subgraph HOST["Serveur hôte Linux"]
        C["Mémoire RAM"]
        D["Données temporaires"]
        C --> D
    end

    B <-->|tmpfs| C

    E["Arrêt du conteneur"]
    F["Données du montage perdues"]

    E --> F

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef deleted fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,B container
    class C,D memory
    class E,F deleted
```

#### Exemple d'utilisation

Créer un conteneur avec un montage tmpfs :

```bash
docker run -dit \
    --name stockage-tmpfs \
    --tmpfs /cache:rw,size=64m \
    alpine:latest sh
```

| Option | Description |
|---|---|
| `--tmpfs` | Créer un montage temporaire en mémoire. |
| `/cache` | Point de montage dans le conteneur. |
| `rw` | Autoriser la lecture et l'écriture. |
| `size=64m` | Limiter la taille du montage à 64 Mio. |

#### Caractéristiques des montages tmpfs

- Stockage temporaire principalement en mémoire vive.
- Absence de persistance après l'arrêt du conteneur.
- Taille maximale configurable.
- Accès rapide aux données temporaires.
- Montage propre au conteneur.
- Disponible pour les conteneurs Linux.

#### Cas d'utilisation

| Cas d'utilisation | Description |
|---|---|
| Cache temporaire | Stocker des données recalculables. |
| Fichiers temporaires | Stocker des fichiers intermédiaires. |
| Traitements applicatifs | Manipuler des données non persistantes. |
| Données de session temporaires | Stocker des sessions pouvant être perdues. |

!!! warning "Consommation mémoire"
    Un montage tmpfs consomme des ressources mémoire
    sur le serveur hôte.

    Il est recommandé de définir une taille maximale
    afin de limiter les risques de saturation.

!!! note "Mémoire et swap"
    Selon la configuration du système Linux, les
    données d'un montage tmpfs peuvent être déplacées
    vers l'espace swap.

    Un montage tmpfs ne garantit donc pas à lui seul
    qu'aucune donnée ne sera écrite sur disque.

### 4.5 Comparaison des mécanismes de stockage

| Caractéristique | Volume | Bind Mount | tmpfs |
|---|---|---|---|
| Persistance après arrêt | Oui | Oui | Non |
| Persistance après suppression du conteneur | Oui, sauf suppression du volume | Oui | Non |
| Gestion du stockage par Docker | Oui | Non | Montage uniquement |
| Emplacement | Géré par Docker | Chemin du serveur hôte | Mémoire / swap |
| Partage entre conteneurs | Oui | Oui | Non |
| Lecture seule | Oui | Oui | Oui |
| Dépendance à un chemin hôte explicite | Non, en usage standard | Oui | Non |
| Sauvegarde possible | Oui | Oui | Pas directement après arrêt |
| Usage principal | Données persistantes | Configuration et développement | Données temporaires |

### 4.6 Choisir le bon mécanisme de stockage

Le choix du mécanisme de stockage dépend
principalement de la nature des données et
des besoins de l'application.

```mermaid
flowchart TD
    A["Besoin de stockage"]
    B{"Les données doivent-elles persister ?"}
    C{"Faut-il accéder directement à un chemin de l'hôte ?"}
    D["Volume Docker"]
    E["Bind Mount"]
    F{"Stockage temporaire en mémoire souhaité ?"}
    G["tmpfs"]
    H["Writable Layer si adaptée"]

    A --> B
    B -->|Oui| C
    B -->|Non| F

    C -->|Non| D
    C -->|Oui| E

    F -->|Oui| G
    F -->|Non| H

    classDef decision fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A,B,C,F decision
    class D volume
    class E bind
    class G memory
```

#### Exemples de choix en environnement professionnel

| Besoin | Solution recommandée |
|---|---|
| Conserver les données PostgreSQL | Volume |
| Conserver les données MySQL | Volume |
| Développer une application Django | Bind Mount |
| Monter une configuration Nginx | Bind Mount en lecture seule |
| Monter des certificats TLS | Bind Mount en lecture seule |
| Stocker un cache temporaire | tmpfs |
| Stocker des fichiers intermédiaires en mémoire | tmpfs |
| Conserver les données Grafana | Volume |

### 4.7 Syntaxes des commandes de montage

Docker propose plusieurs options pour déclarer
les montages lors de la création d'un conteneur.

#### Montage d'un volume

Avec l'option `-v` :

```bash
-v vol-formation:/data
```

Avec l'option `--mount` :

```bash
--mount type=volume,source=vol-formation,target=/data
```

#### Montage d'un Bind Mount

Avec l'option `-v` :

```bash
-v /srv/application:/data
```

Avec l'option `--mount` :

```bash
--mount type=bind,source=/srv/application,target=/data
```

#### Montage tmpfs

Avec l'option `--tmpfs` :

```bash
--tmpfs /cache:rw,size=64m
```

Avec l'option `--mount` :

```bash
--mount type=tmpfs,target=/cache,tmpfs-size=67108864
```

Nous étudierons ces différentes syntaxes plus
en détail dans les sections suivantes.

### 4.8 Conclusion

Docker propose plusieurs mécanismes permettant
de dissocier le stockage des données de la
couche d'écriture des conteneurs.

Les principales différences sont les suivantes :

- Les volumes sont gérés par Docker et adaptés
  aux données persistantes des applications.
- Les Bind Mounts permettent d'accéder directement
  aux fichiers et répertoires du serveur hôte.
- Les montages tmpfs permettent de stocker des
  données temporaires principalement en mémoire.
- Le choix du stockage dépend des besoins de
  persistance, de sécurité et de portabilité.

!!! success "À retenir"
    Une architecture Docker bien conçue doit
    permettre de remplacer les conteneurs sans
    perdre les données importantes des applications.

    Les volumes Docker constituent généralement
    le premier choix pour le stockage persistant
    des données applicatives.




### 5.7 Partager un volume entre plusieurs conteneurs

Un volume Docker peut être monté simultanément
dans plusieurs conteneurs.

Cette fonctionnalité permet à plusieurs applications
d'accéder à un même espace de stockage.

Contrairement aux couches d'écriture des conteneurs,
qui sont isolées les unes des autres, un volume
partagé permet d'accéder aux mêmes données.

#### 5.7.1 Architecture d'un volume partagé

```mermaid
flowchart TD
    subgraph CT1["Conteneur stockage-vol2"]
        A["Application 1"]
        B["/data"]
        A --> B
    end

    subgraph CT2["Conteneur stockage-vol3"]
        C["Application 2"]
        D["/data"]
        C --> D
    end

    subgraph HOST["Stockage du serveur hôte"]
        E["Volume vol-formation"]
        F["formation.txt"]
        G["partage.txt"]

        E --> F
        E --> G
    end

    B <-->|Lecture / Écriture| E
    D <-->|Lecture / Écriture| E

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,D container
    class E,F,G volume
```

Les deux conteneurs disposent de leur propre
système de fichiers et de leur propre couche
d'écriture.

Cependant, leur répertoire `/data` pointe vers
le même volume Docker.

#### 5.7.2 Créer un deuxième conteneur

Dans la section précédente, nous avons créé
le conteneur `stockage-vol2` en utilisant
le volume `vol-formation`.

Créons un deuxième conteneur utilisant
le même volume :

```bash
docker run -dit \
    --name stockage-vol3 \
    -v vol-formation:/data \
    alpine:latest sh
```

Vérifions les conteneurs en cours d'exécution :

```bash
docker ps
```

Résultat simplifié :

```text
CONTAINER ID   IMAGE           COMMAND   NAMES
4b012d48a571   alpine:latest   "sh"      stockage-vol3
a63e5ac674d1   alpine:latest   "sh"      stockage-vol2
```

Les deux conteneurs sont en cours d'exécution
et utilisent le même volume.

#### 5.7.3 Vérifier l'accès aux données partagées

Depuis le premier conteneur :

```bash
docker exec stockage-vol2 cat /data/formation.txt
```

Résultat :

```text
Formation docker
```

Depuis le deuxième conteneur :

```bash
docker exec stockage-vol3 cat /data/formation.txt
```

Résultat :

```text
Formation docker
```

Les deux conteneurs accèdent au même fichier
stocké dans le volume `vol-formation`.

#### 5.7.4 Modifier les données depuis le premier conteneur

Accédons au premier conteneur :

```bash
docker exec -it stockage-vol2 sh
```

Modifions le fichier :

```bash
vi /data/formation.txt
```

Remplaçons son contenu par :

```text
Donnee modifie depuis le conteneur 1
```

Enregistrons le fichier et quittons le conteneur :

```bash
exit
```

Vérifions le contenu depuis le deuxième conteneur :

```bash
docker exec stockage-vol3 cat /data/formation.txt
```

Résultat obtenu :

```text
Donnee modifie depuis le conteneur 1
```

La modification effectuée depuis `stockage-vol2`
est immédiatement visible depuis `stockage-vol3`.

Aucune opération de copie ou de synchronisation
n'est nécessaire.

#### 5.7.5 Créer un fichier depuis le deuxième conteneur

Accédons au deuxième conteneur :

```bash
docker exec -it stockage-vol3 sh
```

Créons un nouveau fichier :

```bash
vi /data/partage.txt
```

Ajoutons le contenu suivant :

```text
Fichier cree depuis vol3
```

Quittons le conteneur :

```bash
exit
```

Vérifions les fichiers depuis le premier conteneur :

```bash
docker exec stockage-vol2 ls -lh /data
```

Résultat simplifié :

```text
-rw-r--r--    1 root root    37 formation.txt
-rw-r--r--    1 root root    25 partage.txt
```

Affichons le contenu du nouveau fichier :

```bash
docker exec stockage-vol2 cat /data/partage.txt
```

Contenu attendu :

```text
Fichier cree depuis vol3
```

Le fichier créé depuis le deuxième conteneur
est également accessible depuis le premier.

#### 5.7.6 Vérifier les données depuis le serveur hôte

```bash
sudo ls -lh \
    /var/lib/docker/volumes/vol-formation/_data/
```

Résultat simplifié :

```text
-rw-r--r-- 1 root root 37 formation.txt
-rw-r--r-- 1 root root 25 partage.txt
```

Les fichiers sont accessibles depuis trois
emplacements différents.

| Environnement | Chemin d'accès |
|---|---|
| stockage-vol2 | `/data/` |
| stockage-vol3 | `/data/` |
| Serveur hôte | `/var/lib/docker/volumes/vol-formation/_data/` |

Ces trois chemins permettent d'accéder aux
mêmes données.

```mermaid
flowchart TD
    A["stockage-vol2 - /data"]
    B["stockage-vol3 - /data"]
    C["Serveur hôte - Répertoire _data"]

    D["Volume vol-formation"]
    E["formation.txt"]
    F["partage.txt"]

    A <-->|Lecture / Écriture| D
    B <-->|Lecture / Écriture| D
    C <-->|Accès local| D

    D --> E
    D --> F

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B container
    class C host
    class D,E,F volume
```

#### 5.7.7 Identifier les conteneurs utilisant un volume

Docker permet de filtrer les conteneurs en
fonction des volumes qu'ils utilisent.

```bash
docker ps -a --filter volume=vol-formation
```

Syntaxe courte :

```bash
docker ps -a -f volume=vol-formation
```

Résultat simplifié :

```text
CONTAINER ID   IMAGE           NAMES
4b012d48a571   alpine:latest   stockage-vol3
a63e5ac674d1   alpine:latest   stockage-vol2
```

| Option | Description |
|---|---|
| `-a` | Afficher tous les conteneurs, y compris ceux arrêtés. |
| `--filter` | Appliquer un filtre aux résultats. |
| `-f` | Forme courte de `--filter`. |
| `volume=vol-formation` | Sélectionner les conteneurs utilisant ce volume. |

Cette commande est particulièrement utile
avant une opération de maintenance ou de
suppression d'un volume.

!!! warning "Syntaxe incorrecte"
    La commande suivante n'est pas valide :

    ```bash
    docker ps -a volume=vol-formation
    ```

    Elle retourne l'erreur suivante :

    ```text
    docker: 'docker ps' accepts no arguments
    ```

    Il est nécessaire d'utiliser l'option
    `--filter` ou `-f`.

#### 5.7.8 Vérifier les montages des deux conteneurs

Inspectons le premier conteneur :

```bash
docker inspect stockage-vol2 \
    --format '{{json .Mounts}}' | jq .
```

Inspectons le deuxième conteneur :

```bash
docker inspect stockage-vol3 \
    --format '{{json .Mounts}}' | jq .
```

Les deux commandes retournent les mêmes
informations de montage :

```json
[
    {
        "Type": "volume",
        "Name": "vol-formation",
        "Source": "/var/lib/docker/volumes/vol-formation/_data",
        "Destination": "/data",
        "Driver": "local",
        "Mode": "z",
        "RW": true,
        "Propagation": ""
    }
]
```

#### Comparaison des montages

| Propriété | stockage-vol2 | stockage-vol3 |
|---|---|---|
| Type | volume | volume |
| Name | vol-formation | vol-formation |
| Destination | /data | /data |
| Driver | local | local |
| RW | true | true |

Les deux conteneurs utilisent la même source
de stockage et disposent d'un montage en
lecture et en écriture.

#### 5.7.9 Cas d'utilisation en production

Le partage de volumes peut être utilisé dans
plusieurs architectures applicatives.

| Cas d'utilisation | Description |
|---|---|
| Application web | Partager les fichiers utilisateurs. |
| Serveur Nginx | Servir des fichiers générés par une autre application. |
| Sauvegarde | Permettre à un conteneur de sauvegarder les données d'une application. |
| Traitement de fichiers | Partager des fichiers entre plusieurs services. |
| Génération de rapports | Mettre les rapports à disposition d'un serveur web. |
| Collecte de journaux | Permettre à un agent de lire des fichiers de logs. |

#### Exemple d'architecture applicative

```mermaid
flowchart TD
    A["Application Django"]
    B["Serveur Nginx"]
    C["Service de sauvegarde"]

    D["Volume fichiers-utilisateurs"]
    E["Documents"]
    F["Images"]
    G["Rapports"]

    A -->|Écriture| D
    D -->|Lecture| B
    D -->|Lecture| C

    D --> E
    D --> F
    D --> G

    classDef application fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef backup fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A,B application
    class C backup
    class D,E,F,G volume
```

!!! warning "Accès concurrents"
    Docker permet à plusieurs conteneurs de monter
    simultanément un même volume.

    Cependant, Docker ne fournit pas de mécanisme
    applicatif de coordination des écritures.

    Les applications doivent gérer elles-mêmes
    les accès concurrents et les verrouillages
    nécessaires.

    Il ne faut pas faire fonctionner plusieurs
    instances indépendantes de MySQL ou PostgreSQL
    sur un même répertoire de données sans une
    architecture explicitement prévue à cet effet.

#### 5.7.10 Conclusion

Cette démonstration nous a permis de constater que :

- Un volume peut être utilisé par plusieurs conteneurs.
- Les conteneurs accèdent aux mêmes données.
- Une modification est visible depuis les autres conteneurs.
- Aucune synchronisation manuelle n'est nécessaire.
- Les couches d'écriture des conteneurs restent indépendantes.
- La commande `docker ps --filter volume` permet
  d'identifier les conteneurs utilisant un volume.

!!! success "À retenir"
    Un volume partagé ne contient pas une copie
    des données pour chaque conteneur.

    Tous les conteneurs qui montent ce volume
    accèdent au même espace de stockage.


### 5.8 Monter un volume en lecture seule (Read Only)

Par défaut, un volume Docker est monté en
lecture et en écriture.

Cependant, certaines applications ont uniquement
besoin de consulter les données.

Docker permet de monter un volume en lecture
seule afin d'empêcher les modifications depuis
un conteneur particulier.

#### 5.8.1 Les modes de montage

| Mode | Signification | Lecture | Écriture |
|---|---|---|---|
| `rw` | Read Write | Oui | Oui, selon les permissions |
| `ro` | Read Only | Oui, selon les permissions | Non |

Le mode `rw` est utilisé par défaut.

Le mode `ro` doit être explicitement déclaré
lors de la création du conteneur.

#### 5.8.2 Architecture d'un volume en lecture seule

```mermaid
flowchart TD
    A["stockage-vol2 - /data"]
    B["stockage-vol3 - /data"]
    C["stockage-vol4 - /data"]

    D["Volume vol-formation"]
    E["formation.txt"]
    F["partage.txt"]

    A <-->|Read Write| D
    B <-->|Read Write| D
    D -->|Read Only| C

    D --> E
    D --> F

    classDef rw fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef ro fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B rw
    class C ro
    class D,E,F volume
```

Dans cette architecture :

- `stockage-vol2` peut lire et modifier les données.
- `stockage-vol3` peut lire et modifier les données.
- `stockage-vol4` peut uniquement lire les données.

Les trois conteneurs utilisent le même volume.

#### 5.8.3 Créer un conteneur avec un montage en lecture seule

```bash
docker run -dit \
    --name stockage-vol4 \
    -v vol-formation:/data:ro \
    alpine:latest
```

#### Explication de la syntaxe

```text
-v NOM_VOLUME:DESTINATION:MODE
```

| Élément | Valeur |
|---|---|
| Volume | vol-formation |
| Destination | /data |
| Mode | ro |

L'option `ro` signifie Read Only.

Elle interdit les opérations d'écriture sur
ce montage depuis le conteneur.

#### 5.8.4 Vérifier le mode de montage

```bash
docker inspect stockage-vol4 \
    --format '{{json .Mounts}}' | jq .
```

Résultat obtenu :

```json
[
    {
        "Type": "volume",
        "Name": "vol-formation",
        "Source": "/var/lib/docker/volumes/vol-formation/_data",
        "Destination": "/data",
        "Driver": "local",
        "Mode": "ro",
        "RW": false,
        "Propagation": ""
    }
]
```

#### Interprétation

| Champ | Valeur | Signification |
|---|---|---|
| Mode | ro | Montage déclaré en lecture seule. |
| RW | false | Écriture interdite sur le montage. |

La valeur `RW: false` confirme que le montage
est accessible en lecture seule.

#### 5.8.5 Vérifier la lecture des données

```bash
docker exec stockage-vol4 cat /data/formation.txt
```

Résultat obtenu :

```text
Donnee modifie depuis le conteneur 1
```

Vérifions le deuxième fichier :

```bash
docker exec stockage-vol4 cat /data/partage.txt
```

Résultat obtenu :

```text
Fichier cree depuis vol3
```

Le montage en lecture seule n'empêche pas
la consultation des fichiers existants.

#### 5.8.6 Tester les opérations d'écriture

Accédons au conteneur :

```bash
docker exec -it stockage-vol4 sh
```

Positionnons-nous dans le volume :

```bash
cd /data
```

##### Création d'un fichier

```bash
touch test-ro.txt
```

Résultat :

```text
touch: test-ro.txt: Read-only file system
```

##### Création d'un répertoire

```bash
mkdir -p test
```

Résultat :

```text
mkdir: can't create directory 'test': Read-only file system
```

##### Modification d'un fichier

```bash
echo "Nouvelle modification" >> /data/formation.txt
```

L'opération échoue avec l'erreur :

```text
Read-only file system
```

##### Suppression d'un fichier

```bash
rm /data/partage.txt
```

Résultat :

```text
rm: can't remove '/data/partage.txt': Read-only file system
```

#### Synthèse des tests

| Opération | Commande | Résultat |
|---|---|---|
| Lecture | `cat` | Autorisée |
| Création d'un fichier | `touch` | Refusée |
| Création d'un répertoire | `mkdir` | Refusée |
| Modification | `echo >>` | Refusée |
| Suppression | `rm` | Refusée |

#### 5.8.7 Vérifier le montage au niveau Linux

Depuis le conteneur :

```bash
mount | grep ' /data '
```

Résultat obtenu :

```text
/dev/mapper/vg_docker-lv_docker on /data type ext4 (ro,relatime)
```

| Élément | Description |
|---|---|
| `/dev/mapper/vg_docker-lv_docker` | Périphérique de stockage sous-jacent. |
| `/data` | Point de montage dans le conteneur. |
| `ext4` | Système de fichiers utilisé. |
| `ro` | Montage en lecture seule. |
| `relatime` | Option de gestion des dates d'accès. |

Le système Linux confirme également que
le montage est en lecture seule.

#### 5.8.8 Vérifier les privilèges de l'utilisateur

Toujours depuis le conteneur :

```bash
id
```

Le résultat indique notamment :

```text
uid=0(root) gid=0(root)
```

Malgré l'utilisation de l'utilisateur root,
les opérations d'écriture précédentes
ont échoué.

!!! info "Permissions Linux et mode de montage"
    Les permissions Linux et les options de
    montage constituent deux mécanismes distincts.

    Dans notre conteneur standard, l'utilisateur
    root ne peut pas écrire dans le volume monté
    en lecture seule.

    Cette protection est appliquée au niveau
    du montage par le noyau Linux.

    Elle ne doit cependant pas être considérée
    comme une protection absolue face à un
    conteneur disposant de privilèges étendus
    lui permettant de modifier ses montages.

Quittons le conteneur :

```bash
exit
```

#### 5.8.9 Modifier les données depuis un conteneur autorisé

Le conteneur `stockage-vol2` possède toujours
un montage en lecture et en écriture.

Ajoutons une nouvelle ligne depuis ce conteneur :

```bash
docker exec stockage-vol2 sh -c \
    'echo "Modification autorisee depuis vol2" >> /data/formation.txt'
```

Vérifions le contenu depuis le conteneur
en lecture seule :

```bash
docker exec stockage-vol4 cat /data/formation.txt
```

Résultat obtenu :

```text
Donnee modifie depuis le conteneur 1
Modification autorisee depuis vol2
```

Le conteneur `stockage-vol4` peut consulter
les modifications effectuées par les autres
conteneurs, mais il ne peut pas modifier
lui-même les données.

```mermaid
flowchart TD
    A["stockage-vol2"]
    B["Écriture autorisée"]

    C["Volume vol-formation"]
    D["formation.txt modifié"]

    E["stockage-vol4"]
    F["Lecture autorisée"]
    G["Écriture refusée"]

    A --> B
    B --> C
    C --> D

    D --> F
    F --> E

    E --> G

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef allowed fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef denied fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,E container
    class B,C,D,F allowed
    class G denied
```

!!! warning "Lecture seule et immutabilité"
    Le mode lecture seule s'applique au montage
    d'un conteneur particulier.

    Il ne rend pas le volume globalement
    immuable.

    Les autres conteneurs disposant d'un montage
    en lecture et en écriture peuvent toujours
    modifier les données.

#### 5.8.10 Cas d'utilisation en production

| Application | Utilisation du montage en lecture seule |
|---|---|
| Nginx | Consulter des fichiers HTML statiques. |
| Agent de supervision | Consulter des fichiers de configuration. |
| Service de sauvegarde | Lire les données sources à sauvegarder. |
| Collecteur de logs | Consulter les journaux applicatifs. |
| Application web | Consulter des documents partagés. |
| Service de reporting | Lire les données générées par une autre application. |

#### Exemple : séparation des responsabilités

```mermaid
flowchart TD
    A["Application - Producteur de données"]
    B["Volume partagé"]
    C["Nginx - Consommateur"]
    D["Service de sauvegarde"]

    A <-->|Read Write| B
    B -->|Read Only| C
    B -->|Read Only| D

    classDef application fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef readonly fill:#fef3c7,stroke:#d97706,color:#92400e

    class A application
    class B volume
    class C,D readonly
```

Cette architecture applique le principe
du moindre privilège.

Chaque conteneur dispose uniquement des
droits nécessaires à son fonctionnement.

#### 5.8.11 Conclusion

Cette démonstration nous a permis de constater que :

- Un volume peut être monté en lecture seule.
- Le mode `ro` interdit les opérations d'écriture.
- Le champ `RW` permet de vérifier le mode de montage.
- Le noyau Linux applique les restrictions du montage.
- Un conteneur en lecture seule peut consulter les
  modifications effectuées par un autre conteneur.
- Un même volume peut être monté avec des modes
  différents selon les conteneurs.

!!! tip "Bonne pratique"
    Il est recommandé de monter les volumes
    en lecture seule lorsque les applications
    n'ont pas besoin de modifier les données.

    Cette pratique réduit les risques de
    modification accidentelle et limite
    les privilèges accordés aux applications.


### 5.9 Différence entre les options -v et --mount

Docker propose deux principales syntaxes pour
monter un volume dans un conteneur :

- L'option `-v`, également appelée `--volume`.
- L'option `--mount`.

Ces deux options permettent de monter un volume
Docker dans un conteneur.

Cependant, leur syntaxe et certaines fonctionnalités
sont différentes.

#### 5.9.1 Utiliser l'option -v

L'option `-v` utilise une syntaxe courte
basée sur des valeurs séparées par le
caractère deux-points.

```text
-v SOURCE:DESTINATION:OPTIONS
```

Exemple :

```bash
docker run -dit \
    --name stockage-v \
    -v vol-formation:/data \
    alpine:latest sh
```

| Élément | Description |
|---|---|
| `vol-formation` | Nom du volume source. |
| `/data` | Point de montage dans le conteneur. |
| Options | Paramètres facultatifs du montage. |

Cette syntaxe est particulièrement pratique
pour les commandes simples et les démonstrations.

#### 5.9.2 Utiliser l'option --mount

L'option `--mount` utilise une syntaxe
explicite basée sur des paramètres séparés
par des virgules.

```text
--mount type=volume,source=NOM_VOLUME,target=DESTINATION
```

Exemple :

```bash
docker run -dit \
    --name stockage-mount \
    --mount type=volume,source=vol-formation,target=/data \
    alpine:latest sh
```

#### Signification des paramètres

| Paramètre | Description |
|---|---|
| `type=volume` | Type de montage utilisé. |
| `source=vol-formation` | Nom du volume source. |
| `target=/data` | Point de montage dans le conteneur. |

Docker accepte également certaines formes
équivalentes.

| Paramètre principal | Alias |
|---|---|
| `source` | `src` |
| `target` | `destination`, `dst` |
| `readonly` | `ro` |

La syntaxe `--mount` est généralement plus
lisible lorsque plusieurs paramètres de
montage doivent être configurés.

#### 5.9.3 Vérifier les données avec les deux syntaxes

Depuis le conteneur créé avec `-v` :

```bash
docker exec stockage-v cat /data/formation.txt
```

Résultat :

```text
Donnee modifie depuis le conteneur 1
Modification autorisee depuis vol2
```

Depuis le conteneur créé avec `--mount` :

```bash
docker exec stockage-mount cat /data/formation.txt
```

Résultat :

```text
Donnee modifie depuis le conteneur 1
Modification autorisee depuis vol2
```

Les deux conteneurs accèdent aux mêmes
données du volume `vol-formation`.

#### Architecture des deux montages

```mermaid
flowchart TD
    A["docker run -v"]
    B["docker run --mount"]

    C["stockage-v - /data"]
    D["stockage-mount - /data"]

    E["Volume vol-formation"]
    F["formation.txt"]
    G["partage.txt"]

    A --> C
    B --> D

    C <-->|Lecture / Écriture| E
    D <-->|Lecture / Écriture| E

    E --> F
    E --> G

    classDef command fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B command
    class C,D container
    class E,F,G volume
```

#### 5.9.4 Comparer les montages avec docker inspect

Inspectons le conteneur créé avec `-v` :

```bash
docker inspect stockage-v \
    --format '{{json .Mounts}}' | jq .
```

Inspectons le conteneur créé avec `--mount` :

```bash
docker inspect stockage-mount \
    --format '{{json .Mounts}}' | jq .
```

Dans notre démonstration, les deux commandes
retournent les mêmes informations :

```json
[
    {
        "Type": "volume",
        "Name": "vol-formation",
        "Source": "/var/lib/docker/volumes/vol-formation/_data",
        "Destination": "/data",
        "Driver": "local",
        "Mode": "z",
        "RW": true,
        "Propagation": ""
    }
]
```

#### Tableau comparatif

| Propriété | Option -v | Option --mount |
|---|---|---|
| Type | volume | volume |
| Name | vol-formation | vol-formation |
| Source | Même répertoire | Même répertoire |
| Destination | /data | /data |
| Driver | local | local |
| RW | true | true |

Dans notre exemple, les deux syntaxes
produisent un montage équivalent.

#### 5.9.5 Monter un volume en lecture seule avec --mount

Avec l'option `-v`, le mode lecture seule
est déclaré avec `:ro`.

```bash
-v vol-formation:/data:ro
```

Avec l'option `--mount`, le mode lecture seule
est déclaré avec le paramètre `readonly`.

```bash
--mount type=volume,source=vol-formation,target=/data,readonly
```

Créons un conteneur utilisant cette syntaxe :

```bash
docker run -dit \
    --name stockage-mount-ro \
    --mount type=volume,source=vol-formation,target=/data,readonly \
    alpine:latest sh
```

#### Vérifier le montage

```bash
docker inspect stockage-mount-ro \
    --format '{{json .Mounts}}' | jq .
```

Résultat obtenu :

```json
[
    {
        "Type": "volume",
        "Name": "vol-formation",
        "Source": "/var/lib/docker/volumes/vol-formation/_data",
        "Destination": "/data",
        "Driver": "local",
        "Mode": "z",
        "RW": false,
        "Propagation": ""
    }
]
```

Nous constatons que le champ `RW` possède
la valeur `false`.

#### Vérifier la lecture

```bash
docker exec stockage-mount-ro cat /data/formation.txt
```

Résultat obtenu :

```text
Donnee modifie depuis le conteneur 1
Modification autorisee depuis vol2
```

#### Vérifier l'écriture

```bash
docker exec stockage-mount-ro touch /data/test-mount.txt
```

Résultat obtenu :

```text
touch: /data/test-mount.txt: Read-only file system
```

Le montage en lecture seule fonctionne
correctement avec l'option `--mount`.

#### 5.9.6 Comprendre les champs Mode et RW

Lors de nos démonstrations, nous avons obtenu
les valeurs suivantes :

| Syntaxe utilisée | Mode | RW |
|---|---|---|
| `-v vol-formation:/data` | z | true |
| `-v vol-formation:/data:ro` | ro | false |
| `--mount` en lecture et écriture | z | true |
| `--mount` avec readonly | z | false |

Le champ `Mode` peut contenir des options
de montage supplémentaires.

L'option `z` est notamment associée à la
gestion des labels SELinux pour les montages
partagés. Sa présence dans les métadonnées
ne signifie pas nécessairement que SELinux
est actif sur le serveur.

Pour déterminer si un montage autorise
l'écriture, il est préférable de consulter
directement le champ `RW`.

```bash
docker inspect stockage-mount-ro \
    --format '{{range .Mounts}}{{.Name}} RW={{.RW}}{{println}}{{end}}'
```

Résultat attendu :

```text
vol-formation RW=false
```

!!! info "À retenir"
    `RW: true` indique que le montage autorise
    la lecture et l'écriture, sous réserve des
    permissions applicables.

    `RW: false` indique que le montage est
    accessible en lecture seule.

#### 5.9.7 Création automatique des volumes

Les deux syntaxes permettent de créer
automatiquement un volume nommé lorsqu'il
n'existe pas encore.

Avec `-v` :

```bash
docker run -dit \
    --name exemple-volume-v \
    -v nouveau-volume-v:/data \
    alpine:latest sh
```

Avec `--mount` :

```bash
docker run -dit \
    --name exemple-volume-mount \
    --mount type=volume,source=nouveau-volume-mount,target=/data \
    alpine:latest sh
```

Si les volumes indiqués n'existent pas,
Docker les crée automatiquement.

Nous étudierons ce comportement plus en
détail dans la section consacrée à la
création automatique des volumes.

#### 5.9.8 Différence importante avec les Bind Mounts

Le comportement des deux syntaxes est
différent lorsqu'un Bind Mount utilise
un chemin source inexistant.

##### Avec l'option -v

```bash
docker run --rm \
    -v /srv/repertoire-inexistant:/data \
    alpine:latest ls /data
```

Si le chemin source n'existe pas, Docker
tente de le créer sous forme de répertoire.

Cela peut masquer une erreur de saisie
dans le chemin source.

##### Avec l'option --mount

```bash
docker run --rm \
    --mount type=bind,source=/srv/repertoire-inexistant,target=/data \
    alpine:latest ls /data
```

Par défaut, si le chemin source n'existe
pas, Docker retourne une erreur.

Exemple de message :

```text
invalid mount config for type "bind":
bind source path does not exist
```

| Situation | Option -v | Option --mount |
|---|---|---|
| Volume nommé inexistant | Création automatique | Création automatique |
| Répertoire source d'un Bind Mount inexistant | Création d'un répertoire | Erreur par défaut |
| Montage en lecture seule | `:ro` | `readonly` |

!!! warning "Attention"
    La création automatique d'un répertoire
    avec l'option `-v` peut entraîner des
    erreurs de configuration difficiles
    à identifier.

    Par exemple, une application peut démarrer
    avec un répertoire vide au lieu du
    répertoire de configuration attendu.

    Les exemples de Bind Mounts présentés ici
    illustrent le comportement des syntaxes.
    Ils seront étudiés dans une section dédiée.

#### 5.9.9 Comparaison générale des syntaxes

| Caractéristique | Option -v | Option --mount |
|---|---|---|
| Syntaxe | Courte | Explicite |
| Séparateur | Deux-points | Virgule |
| Type de montage | Déduit de la syntaxe | Explicitement déclaré |
| Volumes nommés | Oui | Oui |
| Volumes anonymes | Oui | Oui |
| Bind Mounts | Oui | Oui |
| Montage tmpfs | Non | Oui |
| Lecture seule | `:ro` | `readonly` |
| Option `volume-nocopy` | Oui | Oui |
| Options spécifiques au driver de volume | Non | Oui |
| Lisibilité des montages complexes | Limitée | Meilleure |
| Utilisation dans les scripts | Possible | Recommandée |

#### 5.9.10 Recommandations en environnement professionnel

L'option `-v` est adaptée aux commandes
simples et rapides.

```bash
docker run -dit \
    --name application \
    -v vol-application:/data \
    alpine:latest sh
```

L'option `--mount` est particulièrement
adaptée aux scripts d'automatisation
et aux configurations nécessitant
des paramètres explicites.

```bash
docker run -dit \
    --name application \
    --mount type=volume,source=vol-application,target=/data \
    alpine:latest sh
```

Dans les environnements DevOps, une syntaxe
explicite facilite :

- La lecture des scripts.
- La maintenance des configurations.
- L'identification du type de montage.
- La compréhension des paramètres.
- La réduction de certaines erreurs de configuration.
- L'intégration dans les outils d'automatisation.

#### 5.9.11 Conclusion

Cette démonstration nous a permis de constater que :

- Les options `-v` et `--mount` permettent de monter
  des volumes Docker.
- Les deux syntaxes peuvent produire des montages
  équivalents.
- Les deux syntaxes permettent de monter des
  volumes en lecture seule.
- Les deux syntaxes permettent la création
  automatique de volumes nommés.
- Le champ `RW` permet de vérifier si un montage
  autorise l'écriture.
- Le comportement des deux syntaxes diffère
  notamment pour les Bind Mounts dont le chemin
  source n'existe pas.
- L'option `--mount` offre une syntaxe plus
  explicite pour les configurations complexes.

!!! success "À retenir"
    L'option `-v` privilégie la simplicité
    et la rapidité.

    L'option `--mount` privilégie la lisibilité
    et la précision de la configuration.

    Les deux syntaxes restent valides pour
    la gestion des volumes Docker.





### 5.10 Volumes nommés et volumes anonymes

Docker distingue deux catégories de volumes :

- Les volumes nommés (Named Volumes).
- Les volumes anonymes (Anonymous Volumes).

Ces deux catégories permettent de stocker des
données indépendamment de la couche d'écriture
des conteneurs.

La principale différence concerne leur identification
et leur réutilisation.

#### 5.10.1 Les volumes nommés

Un volume nommé possède un nom explicitement
défini par l'administrateur.

Exemple :

```bash
docker volume create vol-formation
```

Ce volume peut ensuite être monté dans un conteneur :

```bash
docker run -dit \
    --name stockage-nomme \
    -v vol-formation:/data \
    alpine:latest sh
```

Le nom `vol-formation` permet d'identifier
facilement le volume et de le réutiliser dans
d'autres conteneurs.

#### 5.10.2 Les volumes anonymes

Un volume anonyme est un volume pour lequel
aucun nom n'est explicitement fourni lors
de sa création.

Docker lui attribue automatiquement un
identifiant unique.

Créons un conteneur avec un volume anonyme :

```bash
docker run -dit \
    --name stockage-anonyme1 \
    -v /data \
    alpine:latest sh
```

Contrairement à nos exemples précédents,
nous avons uniquement indiqué le point
de montage `/data`.

Docker crée automatiquement un volume
anonyme et le monte dans le conteneur.

#### 5.10.3 Architecture des volumes nommés et anonymes

```mermaid
flowchart TD
    A["Volume nommé"]
    B["Volume anonyme"]

    C["Nom défini par l'administrateur"]
    D["Identifiant généré par Docker"]

    E["vol-formation"]
    F["1b1c715e7441..."]

    G["Conteneur - /data"]
    H["Conteneur - /data"]

    A --> C
    B --> D

    C --> E
    D --> F

    E <--> G
    F <--> H

    classDef named fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef anonymous fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A,C,E named
    class B,D,F anonymous
    class G,H container
```

#### 5.10.4 Identifier un volume anonyme

Listons les volumes Docker :

```bash
docker volume ls
```

Lors de notre démonstration, Docker a créé
le volume suivant :

```text
1b1c715e74419d4a373a69ef35dcdfe2c3c4e449c5861a50bcbac578650276fa
```

Inspectons le montage du conteneur :

```bash
docker inspect stockage-anonyme1 \
    --format '{{json .Mounts}}' | jq .
```

Pour récupérer uniquement le nom du volume :

```bash
docker inspect stockage-anonyme1 \
    --format '{{range .Mounts}}{{.Name}}{{end}}'
```

Nous pouvons enregistrer cet identifiant
dans une variable shell :

```bash
VOL_ANONYME=$(docker inspect stockage-anonyme1 \
    --format '{{range .Mounts}}{{.Name}}{{end}}')
```

Afficher la variable :

```bash
echo "$VOL_ANONYME"
```

!!! note "Utilisation des variables"
    L'utilisation d'une variable permet d'éviter
    de recopier manuellement les longs identifiants
    générés par Docker.

    Cette commande suppose que le conteneur
    possède un seul montage.

#### 5.10.5 Inspecter le volume anonyme

```bash
docker volume inspect "$VOL_ANONYME"
```

Extrait du résultat obtenu :

```json
{
    "Driver": "local",
    "Labels": {
        "com.docker.volume.anonymous": ""
    },
    "Name": "1b1c715e74419d4a373a69ef35dcdfe2c3c4e449c5861a50bcbac578650276fa",
    "Scope": "local"
}
```

Dans notre environnement, le label
`com.docker.volume.anonymous` permet
d'identifier le caractère anonyme du volume.

Un volume anonyme possède donc bien un nom
technique, même si celui-ci n'a pas été
choisi par l'administrateur.

#### 5.10.6 Enregistrer des données dans un volume anonyme

Créons un fichier dans le conteneur :

```bash
docker exec stockage-anonyme1 sh -c \
    'echo "Donnees du volume anonyme" > /data/formation.txt'
```

Vérifions son contenu :

```bash
docker exec stockage-anonyme1 cat /data/formation.txt
```

Résultat :

```text
Donnees du volume anonyme
```

Vérifions également le fichier depuis le
serveur hôte :

```bash
sudo cat \
    "/var/lib/docker/volumes/$VOL_ANONYME/_data/formation.txt"
```

Résultat obtenu :

```text
Donnees du volume anonyme
```

Les données sont enregistrées dans le volume
anonyme et non dans la couche d'écriture
du conteneur.

#### 5.10.7 Supprimer le conteneur

Arrêtons le conteneur :

```bash
docker stop stockage-anonyme1
```

Supprimons-le :

```bash
docker rm stockage-anonyme1
```

Vérifions que le volume existe toujours :

```bash
docker volume ls
```

Vérifions également les données :

```bash
sudo cat \
    "/var/lib/docker/volumes/$VOL_ANONYME/_data/formation.txt"
```

Résultat obtenu :

```text
Donnees du volume anonyme
```

La suppression classique du conteneur avec
`docker rm` n'a pas supprimé le volume anonyme.

Les données sont toujours présentes.

!!! info "Persistance des volumes anonymes"
    Un volume anonyme n'est pas nécessairement
    un volume temporaire.

    Il peut continuer à exister après la
    suppression du conteneur qui l'utilisait.

#### 5.10.8 Créer un nouveau conteneur avec un volume anonyme

Créons un deuxième conteneur en utilisant
la même syntaxe :

```bash
docker run -dit \
    --name stockage-anonyme2 \
    -v /data \
    alpine:latest sh
```

Inspectons son montage :

```bash
docker inspect stockage-anonyme2 \
    --format '{{json .Mounts}}' | jq .
```

Docker a généré un nouvel identifiant :

```text
b18c338ac1424044fb506c509275008d38ac9935b7214c5e4eb030efcd7ceebf
```

Essayons de récupérer le fichier créé précédemment :

```bash
docker exec stockage-anonyme2 cat /data/formation.txt
```

Résultat obtenu :

```text
cat: can't open '/data/formation.txt': No such file or directory
```

Le nouveau conteneur utilise un nouveau volume
anonyme.

Docker ne réutilise pas automatiquement
l'ancien volume.

#### 5.10.9 Architecture après recréation du conteneur

```mermaid
flowchart TD
    A["Ancien conteneur stockage-anonyme1"]
    B["Nouveau conteneur stockage-anonyme2"]

    C["Volume anonyme 1"]
    D["Volume anonyme 2"]

    E["formation.txt"]
    F["Volume vide"]

    A -.->|Ancien montage| C
    B -->|Nouveau montage| D

    C --> E
    D --> F

    classDef deleted fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef empty fill:#fef3c7,stroke:#d97706,color:#92400e

    class A deleted
    class B container
    class C,E volume
    class D,F empty
```

Les anciennes données ne sont pas perdues.

Elles sont toujours présentes dans le premier
volume anonyme, mais le nouveau conteneur
ne monte pas ce volume.

#### 5.10.10 Récupérer les données d'un volume anonyme

Il est possible de réutiliser un volume anonyme
en indiquant explicitement son identifiant.

```bash
docker run -dit \
    --name stockage-recuperation \
    -v "$VOL_ANONYME":/data \
    alpine:latest sh
```

Vérifions le contenu :

```bash
docker exec stockage-recuperation cat /data/formation.txt
```

Résultat obtenu :

```text
Donnees du volume anonyme
```

Nous avons récupéré les données de l'ancien
conteneur en montant explicitement le volume
anonyme existant.

```mermaid
flowchart TD
    A["Ancien volume anonyme"]
    B["Identifiant du volume"]
    C["formation.txt"]

    D["Conteneur stockage-recuperation"]
    E["/data"]

    A --> B
    A --> C

    D --> E
    E <-->|Montage explicite| A

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C volume
    class D,E container
```

#### 5.10.11 Comparaison des volumes nommés et anonymes

| Caractéristique | Volume nommé | Volume anonyme |
|---|---|---|
| Nom | Défini par l'administrateur | Généré par Docker |
| Persistance après `docker rm` | Oui | Oui |
| Réutilisation explicite | Facile | Possible avec son identifiant |
| Identification | Simple | Moins pratique |
| Partage entre conteneurs | Oui | Oui |
| Sauvegarde | Possible | Possible |
| Suppression avec `docker volume rm` | Oui, si inutilisé | Oui, si inutilisé |
| Utilisation en production | Généralement recommandée | Selon le besoin |

#### 5.10.12 Conclusion

Les volumes nommés et anonymes utilisent
le même principe de stockage persistant.

Cependant, les volumes nommés facilitent :

- L'identification des données.
- La réutilisation des volumes.
- Les opérations de maintenance.
- L'automatisation des déploiements.
- La sauvegarde et la restauration.
- La gestion du cycle de vie des données.

!!! tip "Bonne pratique"
    Il est généralement préférable d'utiliser
    des volumes nommés pour les données
    importantes des applications.

    Les volumes anonymes peuvent être plus
    difficiles à identifier et à gérer
    lorsque leur nombre augmente.


### 5.11 Création automatique des volumes Docker

Docker permet de créer des volumes de
plusieurs manières.

La commande `docker volume create` n'est
pas obligatoire avant le montage d'un volume.

Un volume peut également être créé :

- Avec l'option `-v`.
- Avec l'option `--mount`.
- À partir de l'instruction `VOLUME` d'un Dockerfile.

#### 5.11.1 Création manuelle et automatique

```mermaid
flowchart TD
    A["Création d'un volume Docker"]

    B["docker volume create"]
    C["docker run -v"]
    D["docker run --mount"]
    E["Instruction VOLUME"]

    F["Création manuelle"]
    G["Création lors de la création du conteneur"]

    H["Volume Docker"]

    A --> B
    A --> C
    A --> D
    A --> E

    B --> F
    C --> G
    D --> G
    E --> G

    F --> H
    G --> H

    classDef command fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef process fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,D,E command
    class F,G process
    class H volume
```

#### 5.11.2 Création automatique avec l'option -v

Créons un conteneur en indiquant un volume
nommé qui n'existe pas encore :

```bash
docker run -dit \
    --name stockage-auto \
    -v vol-auto1:/data \
    alpine:latest sh
```

Vérifions les volumes disponibles :

```bash
docker volume ls
```

Extrait du résultat :

```text
DRIVER    VOLUME NAME
local     vol-auto1
```

Docker a créé automatiquement le volume
`vol-auto1`.

Il n'a pas été nécessaire d'exécuter
préalablement la commande :

```bash
docker volume create vol-auto1
```

#### 5.11.3 Création automatique avec l'option --mount

Créons un autre conteneur :

```bash
docker run -dit \
    --name stockage-auto2 \
    --mount type=volume,source=vol-auto2,target=/data \
    alpine:latest sh
```

Vérifions les volumes :

```bash
docker volume ls
```

Extrait du résultat :

```text
DRIVER    VOLUME NAME
local     vol-auto1
local     vol-auto2
```

Les deux syntaxes permettent donc la
création automatique de volumes nommés.

Si le volume existe déjà, Docker le
réutilise au lieu d'en créer un nouveau.

#### 5.11.4 L'instruction VOLUME dans un Dockerfile

Docker permet également de déclarer
un point de montage directement dans
un Dockerfile.

Syntaxe :

```dockerfile
VOLUME ["/data"]
```

Cette instruction indique que le répertoire
`/data` est destiné à être utilisé comme
point de montage.

Elle ne crée pas immédiatement un volume
pendant la construction de l'image.

Docker crée le volume lors de la création
d'un conteneur, si aucun montage explicite
n'est fourni pour cette destination.

#### 5.11.5 Préparer le Dockerfile

Créons un répertoire de travail :

```bash
mkdir -p ~/formation-docker/tp-volume

cd ~/formation-docker/tp-volume
```

Créons un fichier Dockerfile :

```bash
nano Dockerfile
```

Contenu :

```dockerfile
FROM alpine:latest

RUN mkdir -p /data

VOLUME ["/data"]

CMD ["sh"]
```

#### Explication des instructions

| Instruction | Description |
|---|---|
| `FROM` | Définit l'image de base. |
| `RUN` | Crée le répertoire `/data` dans l'image. |
| `VOLUME` | Déclare `/data` comme point de montage. |
| `CMD` | Définit le shell exécuté par défaut. |

#### 5.11.6 Construire l'image Docker

```bash
docker build -t alpine-volume:v1 .
```

Vérifions l'image :

```bash
docker image ls
```

Lors de notre démonstration, nous avons
obtenu une image nommée :

```text
alpine-volume:v1
```

#### 5.11.7 Inspecter la configuration de l'image

```bash
docker image inspect alpine-volume:v1 \
    --format '{{json .Config.Volumes}}' | jq .
```

Résultat obtenu :

```json
{
    "/data": {}
}
```

Cette configuration confirme que le point
de montage `/data` est déclaré dans les
métadonnées de l'image.

!!! info "Image et volume"
    Une image Docker contient la déclaration
    du point de montage.

    Elle ne contient pas un volume Docker
    déjà créé et associé à ce point de montage.

#### 5.11.8 Créer un conteneur à partir de l'image

```bash
docker run -dit \
    --name stockage-dockerfile \
    alpine-volume:v1
```

Nous n'avons utilisé ni l'option `-v`,
ni l'option `--mount`.

Inspectons les montages :

```bash
docker inspect stockage-dockerfile \
    --format '{{json .Mounts}}' | jq .
```

Extrait du résultat obtenu :

```json
[
    {
        "Type": "volume",
        "Name": "0e59088ac3084d6d9a94c98e062baaa42d6d90b723154d0017813f3068cb3470",
        "Destination": "/data",
        "Driver": "local",
        "RW": true
    }
]
```

Docker a automatiquement créé un volume
anonyme et l'a monté dans `/data`.

#### 5.11.9 Architecture de l'instruction VOLUME

```mermaid
flowchart TD
    A["Dockerfile"]
    B["VOLUME /data"]
    C["docker build"]
    D["Image alpine-volume:v1"]
    E["Métadonnées Config.Volumes"]

    F["docker run"]
    G["Conteneur stockage-dockerfile"]
    H["Volume anonyme"]
    I["/data"]

    A --> B
    B --> C
    C --> D
    D --> E

    D --> F
    F --> G
    F --> H

    G --> I
    I <--> H

    classDef build fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef image fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C build
    class D,E image
    class F,G,I container
    class H volume
```

#### 5.11.10 Vérifier le fonctionnement du volume

Créons un fichier dans le conteneur :

```bash
docker exec stockage-dockerfile sh -c \
    'echo "Volume declare dans le Dockerfile" > /data/test.txt'
```

Vérifions son contenu :

```bash
docker exec stockage-dockerfile cat /data/test.txt
```

Résultat obtenu :

```text
Volume declare dans le Dockerfile
```

Les données sont enregistrées dans le
volume anonyme créé automatiquement.

#### 5.11.11 Utiliser un volume nommé à la place du volume anonyme

L'instruction `VOLUME` n'impose pas
l'utilisation d'un volume anonyme.

Il est possible de fournir explicitement
un volume nommé lors de la création
du conteneur.

```bash
docker run -dit \
    --name stockage-dockerfile2 \
    -v vol-dockerfile:/data \
    alpine-volume:v1
```

Inspectons le montage :

```bash
docker inspect stockage-dockerfile2 \
    --format '{{json .Mounts}}' | jq .
```

Extrait du résultat :

```json
[
    {
        "Type": "volume",
        "Name": "vol-dockerfile",
        "Destination": "/data",
        "Driver": "local",
        "RW": true
    }
]
```

Docker utilise le volume nommé
`vol-dockerfile` à la place du volume
anonyme qui aurait été créé par défaut.

#### 5.11.12 Comparaison des deux conteneurs

```mermaid
flowchart TD
    A["Image alpine-volume:v1"]
    B["VOLUME /data"]

    C["stockage-dockerfile"]
    D["stockage-dockerfile2"]

    E["Volume anonyme"]
    F["Volume nommé vol-dockerfile"]

    A --> B

    B --> C
    B --> D

    C -->|Montage automatique| E
    D -->|Montage explicite| F

    classDef image fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef anonymous fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef named fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B image
    class C,D container
    class E anonymous
    class F named
```

| Conteneur | Type de volume | Création |
|---|---|---|
| stockage-dockerfile | Anonyme | Automatique |
| stockage-dockerfile2 | Nommé | Montage explicite |

#### 5.11.13 Initialisation du contenu d'un volume

Lorsqu'un volume vide est monté sur un
répertoire contenant déjà des fichiers
dans l'image, Docker copie généralement
le contenu existant vers le volume.

Ce comportement permet notamment
d'initialiser certaines données
applicatives.

```mermaid
flowchart LR
    A["Image Docker - /data"]
    B["Fichiers initiaux"]
    C["Volume vide"]
    D["Volume initialisé"]

    A --> B
    B -->|Copie initiale| C
    C --> D

    classDef image fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B image
    class C,D volume
```

Ce comportement peut être désactivé
avec l'option `volume-nocopy`.

Exemple pédagogique :

```bash
docker run -dit \
    --name stockage-nocopy \
    --mount type=volume,source=vol-nocopy,target=/data,volume-nocopy \
    alpine-volume:v1
```

Avec la syntaxe courte, l'option
équivalente est `nocopy` :

```bash
-v vol-nocopy:/data:nocopy
```

!!! warning "Montage sur un répertoire existant"
    Lorsqu'un volume contenant déjà des données
    est monté sur un répertoire de l'image,
    les fichiers initialement présents dans
    ce répertoire sont masqués par le montage.

    Docker ne fusionne pas automatiquement
    les deux ensembles de données.

#### 5.11.14 Synthèse des méthodes de création

| Méthode | Type de volume | Moment de création |
|---|---|---|
| `docker volume create mon-volume` | Nommé | Exécution de la commande |
| `-v mon-volume:/data` | Nommé | Création du conteneur, si absent |
| `-v /data` | Anonyme | Création du conteneur |
| `--mount type=volume,source=mon-volume,target=/data` | Nommé | Création du conteneur, si absent |
| `--mount type=volume,target=/data` | Anonyme | Création du conteneur |
| `VOLUME ["/data"]` | Anonyme par défaut | Création du conteneur sans montage explicite |

#### 5.11.15 Conclusion

Cette démonstration nous a permis de
comprendre que :

- Docker peut créer automatiquement des volumes.
- Les options `-v` et `--mount` permettent
  la création automatique de volumes nommés.
- L'instruction `VOLUME` déclare un point
  de montage dans une image.
- Un volume anonyme peut être créé lors
  de la création du conteneur.
- Un montage explicite permet de remplacer
  ce comportement par l'utilisation d'un
  volume nommé.

!!! tip "Bonne pratique"
    Dans un environnement de production,
    il est préférable de définir explicitement
    les volumes contenant les données importantes
    des applications.


### 5.12 Suppression et nettoyage des volumes Docker

Au cours du cycle de vie des applications,
des volumes peuvent devenir inutilisés.

Ces volumes peuvent continuer à occuper
de l'espace disque, même après la suppression
des conteneurs.

Il est donc nécessaire de savoir identifier
les volumes inutilisés avant de procéder
à leur suppression.

#### 5.12.1 Inventorier les volumes Docker

```bash
docker volume ls
```

Lors de notre démonstration, nous disposions
de sept volumes Docker.

| Volume | Type |
|---|---|
| vol-formation | Nommé |
| vol-auto1 | Nommé |
| vol-auto2 | Nommé |
| vol-dockerfile | Nommé |
| 0e59088ac308... | Anonyme |
| 1b1c715e7441... | Anonyme |
| b18c338ac142... | Anonyme |

Les identifiants des volumes anonymes
sont volontairement abrégés dans ce tableau.

#### 5.12.2 Analyser l'utilisation de l'espace disque

Docker fournit la commande suivante
pour analyser l'espace utilisé par
ses différentes ressources :

```bash
docker system df
```

Résultat obtenu :

```text
TYPE            TOTAL   ACTIVE   SIZE      RECLAIMABLE
Images          4       2        370.8MB   357.7MB (96%)
Containers      6       6        40.96kB   0B (0%)
Local Volumes   7       6        234B      97B (41%)
Build Cache     4       0        3.898MB   12.29kB
```

#### Interprétation

| Champ | Description |
|---|---|
| TOTAL | Nombre total de ressources. |
| ACTIVE | Nombre de ressources actuellement utilisées. |
| SIZE | Espace occupé par les ressources. |
| RECLAIMABLE | Espace potentiellement récupérable. |

Dans notre environnement :

- Sept volumes Docker sont présents.
- Six volumes sont utilisés par des conteneurs.
- Un volume n'est associé à aucun conteneur.
- 97 octets sont potentiellement récupérables.

!!! warning "Espace récupérable"
    Une ressource considérée comme récupérable
    par Docker n'est pas nécessairement inutile.

    Elle peut contenir des données importantes
    destinées à être réutilisées ultérieurement.

#### 5.12.3 Analyser chaque volume individuellement

Pour obtenir davantage de détails :

```bash
docker system df -v
```

Extrait simplifié du résultat obtenu :

```text
VOLUME NAME        LINKS    SIZE
vol-auto1          1        36B
vol-auto2          1        41B
0e59088ac308...    1        34B
vol-dockerfile     1        0B
vol-formation      0        97B
1b1c715e7441...    1        26B
b18c338ac142...    1        0B
```

| Champ | Description |
|---|---|
| VOLUME NAME | Nom du volume Docker. |
| LINKS | Nombre de conteneurs référençant le volume. |
| SIZE | Taille des données du volume. |

Le volume `vol-formation` possède :

- Aucun conteneur associé.
- Une taille de 97 octets.

Il est donc considéré comme inutilisé
par Docker, même s'il contient encore
les données de nos démonstrations.

#### 5.12.4 Identifier les volumes inutilisés

Docker permet de filtrer les volumes
qui ne sont référencés par aucun conteneur.

```bash
docker volume ls --filter dangling=true
```

Résultat obtenu :

```text
DRIVER    VOLUME NAME
local     vol-formation
```

Pour afficher les volumes utilisés :

```bash
docker volume ls --filter dangling=false
```

Cette commande affiche les volumes
référencés par au moins un conteneur.

| Filtre | Description |
|---|---|
| `dangling=true` | Volumes non référencés par un conteneur. |
| `dangling=false` | Volumes référencés par un conteneur. |

#### Architecture des volumes utilisés et inutilisés

```mermaid
flowchart TD
    A["Volumes Docker"]

    B["Volumes utilisés"]
    C["Volumes inutilisés"]

    D["Conteneur actif"]
    E["Conteneur arrêté"]

    F["Aucun conteneur associé"]
    G["Données éventuellement présentes"]

    A --> B
    A --> C

    B --> D
    B --> E

    C --> F
    F --> G

    classDef docker fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef used fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef unused fill:#fef3c7,stroke:#d97706,color:#92400e

    class A docker
    class B,D,E used
    class C,F,G unused
```

!!! info "Définition d'un volume dangling"
    Un volume dangling est un volume qui
    n'est référencé par aucun conteneur.

    Cela ne signifie pas que son contenu
    est vide ou sans importance.

#### 5.12.5 Identifier les conteneurs utilisant un volume

Avant de supprimer un volume, il est
recommandé d'identifier les conteneurs
qui l'utilisent.

```bash
docker ps -a --filter volume=vol-auto1
```

Résultat simplifié :

```text
CONTAINER ID   IMAGE           STATUS   NAMES
5d05533d8fb8   alpine:latest   Up       stockage-auto
```

Le volume `vol-auto1` est utilisé par
le conteneur `stockage-auto`.

#### 5.12.6 Essayer de supprimer un volume utilisé

```bash
docker volume rm vol-auto1
```

Résultat obtenu :

```text
Error response from daemon: remove vol-auto1:
volume is in use
```

Docker refuse de supprimer un volume
référencé par un conteneur.

Cette protection évite notamment la
suppression accidentelle d'un volume
utilisé par une application.

#### 5.12.7 Arrêter le conteneur

Arrêtons le conteneur utilisant le volume :

```bash
docker stop stockage-auto
```

Essayons de nouveau de supprimer le volume :

```bash
docker volume rm vol-auto1
```

Résultat obtenu :

```text
Error response from daemon: remove vol-auto1:
volume is in use
```

Malgré l'arrêt du conteneur, Docker refuse
toujours de supprimer le volume.

Vérifions le conteneur :

```bash
docker ps -a --filter volume=vol-auto1
```

Résultat simplifié :

```text
CONTAINER ID   IMAGE           STATUS         NAMES
5d05533d8fb8   alpine:latest   Exited (137)   stockage-auto
```

Le conteneur est arrêté, mais il existe
toujours.

Sa configuration contient encore une
référence vers le volume.

!!! warning "Arrêt et suppression"
    Arrêter un conteneur ne supprime pas
    sa configuration.

    Le volume reste référencé tant que
    le conteneur existe.

#### 5.12.8 Supprimer le conteneur

Supprimons maintenant le conteneur :

```bash
docker rm stockage-auto
```

Résultat :

```text
stockage-auto
```

La référence entre le conteneur et le
volume est supprimée.

Vérifions que le volume peut désormais
être supprimé :

```bash
docker volume rm vol-auto1
```

Résultat obtenu :

```text
vol-auto1
```

Le volume a été supprimé avec succès.

#### 5.12.9 Comprendre le cycle de suppression

```mermaid
flowchart TD
    A["Conteneur actif"]
    B["Volume référencé"]

    C["docker stop"]
    D["Conteneur arrêté"]
    E["Volume toujours référencé"]

    F["docker rm"]
    G["Conteneur supprimé"]
    H["Volume non référencé"]

    I["docker volume rm"]
    J["Volume et données supprimés"]

    A --> B
    A --> C
    C --> D
    D --> E

    D --> F
    F --> G
    G --> H

    H --> I
    I --> J

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef used fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef available fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef deleted fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,C,D,F container
    class B,E used
    class H available
    class G,I,J deleted
```

#### Synthèse des états

| État du conteneur | Volume référencé | Suppression du volume possible |
|---|---|---|
| En cours d'exécution | Oui | Non |
| Arrêté | Oui | Non |
| Supprimé | Non, si aucun autre conteneur ne l'utilise | Oui |

#### 5.12.10 Supprimer un conteneur avec docker rm -v

Docker propose également l'option `-v`
lors de la suppression d'un conteneur.

Syntaxe :

```bash
docker rm -v NOM_CONTENEUR
```

Cette option permet de supprimer les
volumes anonymes associés au conteneur,
lorsqu'ils ne sont pas utilisés par
d'autres conteneurs.

Exemple pédagogique :

```bash
docker stop stockage-anonyme2

docker rm -v stockage-anonyme2
```

Dans cet exemple, le volume anonyme
créé automatiquement pour le conteneur
peut également être supprimé.

En revanche, un volume monté explicitement
par son nom n'est pas supprimé par cette
option.

Cela concerne également un ancien volume
anonyme réutilisé explicitement par son
identifiant.

| Commande | Volume nommé | Volume anonyme associé |
|---|---|---|
| `docker rm` | Conservé | Conservé |
| `docker rm -v` | Conservé | Supprimé si les conditions le permettent |

!!! danger "Attention"
    L'option `-v` peut entraîner la perte
    définitive des données contenues dans
    les volumes anonymes concernés.

#### 5.12.11 Suppression automatique avec docker run --rm

L'option `--rm` permet de supprimer
automatiquement un conteneur lorsqu'il
se termine.

Exemple pédagogique :

```bash
docker run --rm \
    -v /data \
    alpine:latest \
    sh -c 'echo "Donnees temporaires" > /data/test.txt'
```

Dans cet exemple :

- Docker crée un conteneur.
- Docker crée un volume anonyme.
- Le conteneur écrit un fichier.
- Le processus principal se termine.
- Docker supprime automatiquement le conteneur.
- Le volume anonyme associé est également supprimé
  s'il n'est pas utilisé ailleurs.

Avec un volume nommé :

```bash
docker run --rm \
    -v vol-formation:/data \
    alpine:latest \
    ls /data
```

Le conteneur est supprimé à la fin de
son exécution, mais le volume nommé
`vol-formation` est conservé.

#### 5.12.12 Nettoyer les volumes inutilisés avec docker volume prune

Docker fournit une commande permettant
de supprimer des volumes inutilisés.

```bash
docker volume prune
```

Sur les versions modernes de Docker,
cette commande supprime par défaut
les volumes anonymes inutilisés.

Pour inclure également les volumes
nommés inutilisés :

```bash
docker volume prune -a
```

| Commande | Volumes anonymes inutilisés | Volumes nommés inutilisés |
|---|---|---|
| `docker volume prune` | Supprimés | Conservés par défaut |
| `docker volume prune -a` | Supprimés | Supprimés |

L'option `--force` ou `-f` permet
de supprimer la demande de confirmation.

Elle doit être utilisée avec précaution,
notamment dans les scripts d'automatisation.

!!! danger "Risque de perte de données"
    La commande `docker volume prune -a`
    peut supprimer des volumes contenant
    des données importantes.

    Un volume peut être inutilisé parce
    qu'une application a été temporairement
    supprimée ou est en cours de maintenance.

    Il est indispensable de vérifier les
    volumes concernés avant tout nettoyage.

!!! note "Compatibilité"
    Le comportement de `docker volume prune`
    dépend de la version de Docker.

    Vérifiez les options disponibles avec :

    ```bash
    docker volume prune --help
    ```

#### 5.12.13 Nettoyage sélectif des volumes

En production, il est préférable
d'effectuer un nettoyage contrôlé.

##### Étape 1 : identifier les volumes inutilisés

```bash
docker volume ls --filter dangling=true
```

##### Étape 2 : inspecter le volume

```bash
docker volume inspect vol-formation
```

##### Étape 3 : vérifier les conteneurs associés

```bash
docker ps -a --filter volume=vol-formation
```

##### Étape 4 : consulter l'espace utilisé

```bash
docker system df -v
```

##### Étape 5 : vérifier les données

Il est possible de monter temporairement
le volume existant en lecture seule
dans un conteneur d'inspection.

```bash
docker run --rm \
    --mount type=volume,source=vol-formation,target=/data,readonly \
    alpine:latest \
    ls -lah /data
```

Cette méthode permet de consulter les
données sans modifier le contenu du
volume.

##### Étape 6 : sauvegarder les données si nécessaire

Avant toute suppression, il faut
s'assurer que les données importantes
sont sauvegardées.

Nous étudierons les procédures de
sauvegarde et de restauration dans
une section dédiée.

##### Étape 7 : supprimer uniquement le volume identifié

Syntaxe :

```bash
docker volume rm NOM_VOLUME
```

Cette commande ne doit être exécutée
qu'après validation de la suppression.

Dans notre environnement, nous conservons
le volume `vol-formation`, car il contient
les données utilisées pendant la formation.

#### 5.12.14 Méthodologie de nettoyage en production

```mermaid
flowchart TD
    A["Inventorier les volumes"]
    B["Identifier les volumes inutilisés"]
    C["Inspecter le volume"]
    D{"Conteneur associé ?"}
    E["Conserver le volume"]
    F["Vérifier le contenu"]
    G{"Données nécessaires ?"}
    H["Conserver ou sauvegarder"]
    I["Valider la suppression"]
    J["Supprimer le volume"]
    K["Vérifier l'espace récupéré"]

    A --> B
    B --> C
    C --> D

    D -->|Oui| E
    D -->|Non| F

    F --> G
    G -->|Oui| H
    G -->|Non| I

    I --> J
    J --> K

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef safe fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef deleted fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,B,C,F,K process
    class D,G,I decision
    class E,H safe
    class J deleted
```

#### 5.12.15 Conclusion

Cette démonstration nous a permis de
constater que :

- Un volume peut exister sans conteneur associé.
- Un volume inutilisé peut contenir des données.
- Un conteneur arrêté conserve ses références
  vers les volumes.
- Docker refuse de supprimer un volume
  référencé par un conteneur.
- La suppression du conteneur permet de
  libérer sa référence vers le volume.
- La suppression d'un volume entraîne la
  perte de ses données locales.

Les options `docker rm -v`, `docker run --rm`
et `docker volume prune` constituent des
mécanismes supplémentaires de nettoyage.

!!! tip "Bonne pratique"
    Il ne faut jamais supprimer un volume
    uniquement parce qu'il est identifié
    comme inutilisé.

    La vérification de son contenu et de
    son rôle applicatif doit précéder
    toute opération de nettoyage.


### 5.13 Commandes à retenir

#### Gestion des volumes

| Commande | Description |
|---|---|
| `docker volume ls` | Lister les volumes. |
| `docker volume create mon-volume` | Créer un volume nommé. |
| `docker volume inspect mon-volume` | Inspecter un volume. |
| `docker volume rm mon-volume` | Supprimer un volume inutilisé. |
| `docker volume prune` | Nettoyer les volumes anonymes inutilisés sur les versions modernes. |
| `docker volume prune -a` | Nettoyer également les volumes nommés inutilisés. |

#### Montage des volumes

| Commande ou option | Description |
|---|---|
| `-v mon-volume:/data` | Monter un volume nommé. |
| `-v /data` | Créer et monter un volume anonyme. |
| `-v mon-volume:/data:ro` | Monter un volume en lecture seule. |
| `--mount type=volume,source=mon-volume,target=/data` | Déclarer explicitement un montage de volume. |
| `--mount type=volume,source=mon-volume,target=/data,readonly` | Monter un volume en lecture seule. |
| `VOLUME ["/data"]` | Déclarer un point de montage dans un Dockerfile. |

#### Diagnostic et inspection

| Commande | Description |
|---|---|
| `docker inspect CONTENEUR` | Inspecter la configuration d'un conteneur. |
| `docker inspect CONTENEUR --format '{{json .Mounts}}'` | Afficher les montages du conteneur. |
| `docker ps -a --filter volume=mon-volume` | Identifier les conteneurs utilisant un volume. |
| `docker volume ls -f dangling=true` | Lister les volumes inutilisés. |
| `docker volume ls -f dangling=false` | Lister les volumes utilisés. |
| `docker system df` | Analyser l'utilisation de l'espace disque. |
| `docker system df -v` | Afficher les détails de l'espace utilisé. |
| `docker diff CONTENEUR` | Observer les modifications de la couche d'écriture. |

#### Suppression et nettoyage

| Commande | Description |
|---|---|
| `docker stop CONTENEUR` | Arrêter un conteneur. |
| `docker rm CONTENEUR` | Supprimer un conteneur. |
| `docker rm -v CONTENEUR` | Supprimer le conteneur et ses volumes anonymes éligibles. |
| `docker run --rm` | Supprimer automatiquement le conteneur après son exécution. |


### 5.14 Conclusion

Dans cette section, nous avons étudié
le fonctionnement et la gestion des
volumes Docker.

Nous avons notamment appris à :

- Créer et inspecter des volumes Docker.
- Identifier leur emplacement sur le serveur.
- Comprendre leur relation avec le stockage LVM.
- Monter un volume dans un conteneur.
- Conserver les données après la suppression
  d'un conteneur.
- Partager un volume entre plusieurs conteneurs.
- Monter un volume en lecture seule.
- Utiliser les options `-v` et `--mount`.
- Distinguer les volumes nommés et anonymes.
- Récupérer les données d'un volume anonyme.
- Créer automatiquement des volumes.
- Utiliser l'instruction `VOLUME` dans un Dockerfile.
- Identifier les volumes utilisés et inutilisés.
- Comprendre les mécanismes de suppression
  et de nettoyage.

#### Architecture récapitulative

```mermaid
flowchart TD
    A["Gestion des volumes Docker"]

    B["Création"]
    C["Montage"]
    D["Exploitation"]
    E["Maintenance"]

    F["Volumes nommés"]
    G["Volumes anonymes"]

    H["Option -v"]
    I["Option --mount"]
    J["Dockerfile VOLUME"]

    K["Persistance"]
    L["Partage"]
    M["Lecture seule"]

    N["Inspection"]
    O["Sauvegarde"]
    P["Nettoyage"]

    A --> B
    A --> C
    A --> D
    A --> E

    B --> F
    B --> G

    C --> H
    C --> I
    C --> J

    D --> K
    D --> L
    D --> M

    E --> N
    E --> O
    E --> P

    classDef main fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef creation fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef mount fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef usage fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef maintenance fill:#f1f5f9,stroke:#64748b,color:#334155

    class A main
    class B,F,G creation
    class C,H,I,J mount
    class D,K,L,M usage
    class E,N,O,P maintenance
```

!!! success "À retenir"
    Les volumes Docker permettent de dissocier
    les données du cycle de vie des conteneurs.

    Ils constituent un mécanisme essentiel
    pour le déploiement des applications
    nécessitant un stockage persistant.

    Une bonne gestion des volumes repose
    sur leur identification, leur sécurisation,
    leur sauvegarde et la maîtrise de leur
    cycle de vie.

Dans la section suivante, nous étudierons
les Bind Mounts, qui permettent de monter
directement les fichiers et les répertoires
du serveur hôte dans les conteneurs.




## 6. Gestion des Bind Mounts Docker

Dans la section précédente, nous avons étudié
les volumes Docker, qui permettent de stocker
des données dans un espace géré par Docker.

Docker propose également un autre mécanisme
de stockage appelé **Bind Mount**.

Ce mécanisme permet de monter directement
un fichier ou un répertoire du serveur hôte
dans un conteneur.

### 6.1 Comprendre les Bind Mounts

Un Bind Mount permet de rendre accessible
un chemin du serveur hôte depuis le système
de fichiers d'un conteneur.

Contrairement aux volumes Docker, le chemin
source est directement choisi et géré par
l'administrateur du serveur.

Par exemple, nous pouvons monter le répertoire :

```text
/srv/formation-docker/data
```

Dans le répertoire suivant d'un conteneur :

```text
/data
```

Les deux chemins permettent alors d'accéder
aux mêmes données.

#### Principe de fonctionnement

| Élément | Description |
|---|---|
| Source | Fichier ou répertoire du serveur hôte. |
| Destination | Point de montage dans le conteneur. |
| Mode | Lecture seule ou lecture et écriture. |
| Gestion des données | Administrateur du serveur hôte. |
| Persistance | Indépendante du cycle de vie du conteneur. |

#### Caractéristiques des Bind Mounts

- Accès direct aux fichiers du serveur hôte.
- Persistance des données.
- Possibilité de monter un fichier individuel.
- Possibilité de monter un répertoire complet.
- Partage des données entre plusieurs conteneurs.
- Prise en charge du mode lecture seule.
- Dépendance à l'organisation du système de fichiers
  du serveur hôte.

!!! info "Différence avec un volume Docker"
    Un volume Docker est géré par Docker.

    Un Bind Mount utilise directement un chemin
    du système de fichiers du serveur hôte.


### 6.2 Architecture d'un Bind Mount

#### 6.2.1 Architecture générale

```mermaid
flowchart TD
    subgraph HOST["Serveur hôte - Debian 13"]
        A["Système de fichiers Linux"]
        B["/srv/formation-docker/data"]
        C["formation.txt"]
        D["application.conf"]

        A --> B
        B --> C
        B --> D
    end

    subgraph CT["Conteneur Docker"]
        E["Application"]
        F["/data"]

        E --> F
    end

    F <-->|Bind Mount| B

    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A host
    class E,F container
    class B,C,D data
```

Le répertoire `/data` du conteneur permet
d'accéder directement au contenu du répertoire
`/srv/formation-docker/data` du serveur hôte.

Docker ne crée pas une copie indépendante
des fichiers.

Les données sont accessibles à travers
deux chemins différents.

#### 6.2.2 Comparaison architecturale avec les volumes

```mermaid
flowchart TD
    subgraph VOL["Volume Docker"]
        A["Conteneur - /data"]
        B["Volume vol-formation"]
        C["/var/lib/docker/volumes/vol-formation/_data"]

        A <--> B
        B --> C
    end

    subgraph BIND["Bind Mount"]
        D["Conteneur - /data"]
        E["/srv/formation-docker/data"]

        D <--> E
    end

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,D container
    class B,C volume
    class E bind
```

Dans notre environnement de formation :

- Les volumes Docker utilisant le driver `local`
  sont stockés sous `/var/lib/docker/volumes`.
- Les Bind Mounts peuvent utiliser des chemins
  situés en dehors de `/var/lib/docker`.
- L'emplacement physique des données dépend
  du système de fichiers contenant le chemin source.

!!! note "Stockage physique"
    Un Bind Mount ne stocke pas nécessairement
    ses données sur le disque dédié à Docker.

    Il utilise le système de fichiers sur lequel
    se trouve son répertoire source.


### 6.3 Préparer le répertoire sur le serveur hôte

Pour illustrer le fonctionnement des Bind Mounts,
nous allons utiliser l'environnement suivant :

| Élément | Valeur |
|---|---|
| Serveur | zone-B24 |
| Système | Debian 13 |
| Image Docker | alpine:latest |
| Répertoire source | /srv/formation-docker/data |
| Destination | /data |
| Conteneur | stockage-bind1 |

#### 6.3.1 Créer le répertoire de stockage

Depuis le serveur hôte :

```bash
sudo mkdir -p /srv/formation-docker/data
```

Vérifions sa création :

```bash
ls -ld /srv/formation-docker/data
```

Le répertoire est initialement créé avec
les droits de l'utilisateur root.

#### 6.3.2 Attribuer les droits à l'utilisateur

Dans notre environnement de formation,
nous pouvons attribuer ce répertoire
à l'utilisateur courant :

```bash
sudo chown "$(id -u):$(id -g)" \
    /srv/formation-docker/data
```

Définissons les permissions :

```bash
chmod 755 /srv/formation-docker/data
```

Vérifions les permissions :

```bash
ls -ld /srv/formation-docker/data
```

Exemple de résultat :

```text
drwxr-xr-x 2 dev dev 4096 /srv/formation-docker/data
```

| Permission | Description |
|---|---|
| Propriétaire | Lecture, écriture et accès. |
| Groupe | Lecture et accès. |
| Autres | Lecture et accès. |

!!! warning "Permissions"
    Les permissions doivent être adaptées
    aux besoins réels de l'application.

    Il ne faut pas utiliser systématiquement
    `chmod 777` pour résoudre un problème
    d'accès aux données.

#### 6.3.3 Créer un premier fichier

Créons un fichier directement depuis
le serveur hôte :

```bash
echo "Fichier cree depuis le serveur hote" \
    > /srv/formation-docker/data/formation.txt
```

Vérifions son contenu :

```bash
cat /srv/formation-docker/data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
```

Listons le contenu du répertoire :

```bash
ls -lah /srv/formation-docker/data/
```

Le fichier existe sur le serveur hôte
avant même la création du conteneur.

#### 6.3.4 Identifier le stockage physique

```bash
df -hT /srv/formation-docker/data/
```

Cette commande permet d'identifier :

- Le périphérique de stockage.
- Le type de système de fichiers.
- La capacité totale.
- L'espace utilisé.
- L'espace disponible.
- Le point de montage.

Nous pouvons également utiliser :

```bash
findmnt -T /srv/formation-docker/data/
```

Comparons avec le stockage Docker :

```bash
df -hT /var/lib/docker/
```

Dans notre environnement, `/var/lib/docker`
est monté sur le volume logique suivant :

```text
/dev/mapper/vg_docker-lv_docker
```

Ce volume logique dispose d'une capacité
d'environ 40 Go.

En revanche, si `/srv` ne possède pas
de montage dédié, les données du Bind Mount
sont stockées sur le système de fichiers
racine du serveur.

#### Architecture du stockage physique

```mermaid
flowchart TD
    A["Serveur zone-B24"]

    B["Système de fichiers racine"]
    C["Volume logique Docker - 40 Go"]

    D["/srv/formation-docker/data"]
    E["/var/lib/docker"]

    F["Données du Bind Mount"]
    G["Images et volumes Docker"]

    A --> B
    A --> C

    B --> D
    C --> E

    D --> F
    E --> G

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef root fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef docker fill:#dcfce7,stroke:#16a34a,color:#166534

    class A host
    class B,D,F root
    class C,E,G docker
```

Ce schéma suppose que `/srv` appartient
au système de fichiers racine.

!!! warning "Surveillance de l'espace disque"
    Déplacer le stockage Docker vers un disque
    dédié ne signifie pas que tous les Bind Mounts
    utiliseront automatiquement ce disque.

    Il faut également surveiller les systèmes
    de fichiers contenant leurs chemins sources.


### 6.4 Monter un répertoire avec l'option -v

#### 6.4.1 Syntaxe générale

```text
-v CHEMIN_HOTE:CHEMIN_CONTENEUR:OPTIONS
```

| Paramètre | Description |
|---|---|
| CHEMIN_HOTE | Chemin source sur le serveur Docker. |
| CHEMIN_CONTENEUR | Point de montage dans le conteneur. |
| OPTIONS | Options facultatives du montage. |

#### 6.4.2 Créer le conteneur

```bash
docker run -dit \
    --name stockage-bind1 \
    -v /srv/formation-docker/data:/data \
    alpine:latest sh
```

#### Explication de la commande

| Option | Description |
|---|---|
| `docker run` | Créer et démarrer un conteneur. |
| `-d` | Exécuter le conteneur en arrière-plan. |
| `-i` | Maintenir l'entrée standard ouverte. |
| `-t` | Allouer un pseudo-terminal. |
| `--name` | Définir le nom du conteneur. |
| `-v` | Déclarer le montage. |
| `alpine:latest` | Image utilisée. |
| `sh` | Shell exécuté dans le conteneur. |

#### 6.4.3 Vérifier le conteneur

```bash
docker ps
```

Exemple de résultat simplifié :

```text
IMAGE           COMMAND   STATUS   NAMES
alpine:latest   "sh"      Up       stockage-bind1
```

Le conteneur est en cours d'exécution.

#### 6.4.4 Vérifier les fichiers montés

```bash
docker exec stockage-bind1 ls -lah /data
```

Le fichier `formation.txt` doit être présent.

Affichons son contenu :

```bash
docker exec stockage-bind1 cat /data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
```

Le fichier créé sur le serveur hôte
est directement accessible depuis
le conteneur.

Aucune opération de copie manuelle
n'est nécessaire.

#### Architecture du montage

```mermaid
flowchart TD
    A["Serveur hôte"]
    B["/srv/formation-docker/data"]
    C["formation.txt"]

    D["Conteneur stockage-bind1"]
    E["/data"]
    F["cat /data/formation.txt"]

    A --> B
    B --> C

    D --> E
    E <-->|Bind Mount| B
    F --> E

    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B host
    class D,E,F container
    class C data
```


### 6.5 Vérifier le montage du Bind Mount

#### 6.5.1 Inspecter le conteneur

Docker permet de consulter les informations
relatives aux montages d'un conteneur.

```bash
docker inspect stockage-bind1 \
    --format '{{json .Mounts}}' | jq .
```

Exemple de résultat :

```json
[
    {
        "Type": "bind",
        "Source": "/srv/formation-docker/data",
        "Destination": "/data",
        "Mode": "",
        "RW": true,
        "Propagation": "rprivate"
    }
]
```

Certaines valeurs peuvent varier selon
la version de Docker et les options utilisées.

#### 6.5.2 Interprétation du résultat

| Champ | Valeur | Description |
|---|---|---|
| Type | bind | Type de montage utilisé. |
| Source | /srv/formation-docker/data | Chemin sur le serveur hôte. |
| Destination | /data | Point de montage dans le conteneur. |
| Mode | Vide | Aucune option supplémentaire indiquée dans cet exemple. |
| RW | true | Montage en lecture et en écriture. |
| Propagation | rprivate | Mode de propagation des montages. |

Le champ `Type` permet notamment de
distinguer un Bind Mount d'un volume Docker.

#### 6.5.3 Comparaison des informations de montage

| Champ | Volume Docker | Bind Mount |
|---|---|---|
| Type | volume | bind |
| Name | Nom du volume | Non applicable |
| Source | Répertoire géré par Docker | Chemin du serveur hôte |
| Destination | /data | /data |
| Driver | local, par exemple | Non applicable |
| RW | true ou false | true ou false |

#### 6.5.4 Vérifier les volumes Docker

```bash
docker volume ls
```

Le Bind Mount ne crée pas de nouvel objet
volume dans Docker.

Le répertoire `/srv/formation-docker/data`
n'apparaît donc pas comme un volume dans
le résultat de cette commande.

!!! info "Diagnostic"
    La commande `docker volume ls` permet
    d'afficher les volumes Docker.

    Pour identifier les Bind Mounts d'un
    conteneur, il faut consulter sa configuration
    avec `docker inspect`.

#### 6.5.5 Vérifier le montage depuis le conteneur

```bash
docker exec stockage-bind1 \
    sh -c "mount | grep ' /data '"
```

Cette commande permet d'observer le montage
du répertoire `/data` au niveau Linux.

Nous pouvons également identifier le
système de fichiers utilisé :

```bash
docker exec stockage-bind1 df -h /data
```

L'espace disponible correspond au système
de fichiers contenant le répertoire source
sur le serveur hôte.

#### 6.5.6 Comprendre la propagation rprivate

La propagation des montages détermine
la manière dont les événements de montage
et de démontage sont propagés entre
différents espaces de montage.

Docker utilise généralement `rprivate`
par défaut pour les Bind Mounts.

| Mode | Description |
|---|---|
| private | Pas de propagation des événements de montage. |
| rprivate | Comportement privé appliqué récursivement. |
| shared | Propagation bidirectionnelle des montages. |
| rshared | Propagation partagée récursive. |
| slave | Propagation depuis le montage maître uniquement. |
| rslave | Propagation unidirectionnelle récursive. |

!!! note "Propagation et modification des fichiers"
    La propagation des montages ne concerne
    pas la synchronisation du contenu des fichiers.

    Même avec `rprivate`, les modifications
    apportées aux fichiers partagés restent
    visibles depuis l'hôte et le conteneur.

    La propagation concerne les événements
    de montage et de démontage.

Dans la majorité des déploiements
applicatifs classiques, le mode par défaut
est suffisant.


### 6.6 Synchronisation des données entre l'hôte et le conteneur

Un Bind Mount permet d'accéder aux mêmes
données depuis le serveur hôte et le conteneur.

Les modifications effectuées d'un côté
sont visibles de l'autre côté, sous réserve
des permissions applicables.

Il ne s'agit pas d'un mécanisme de
synchronisation ou de réplication.

Les deux environnements accèdent aux
mêmes fichiers.

#### 6.6.1 Modifier un fichier depuis le serveur hôte

```bash
echo "Modification depuis le serveur hote" \
    >> /srv/formation-docker/data/formation.txt
```

Vérifions le contenu depuis le conteneur :

```bash
docker exec stockage-bind1 cat /data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
Modification depuis le serveur hote
```

La modification effectuée sur le serveur
est visible depuis le conteneur.

#### 6.6.2 Créer un fichier depuis le conteneur

```bash
docker exec stockage-bind1 sh -c \
    'echo "Fichier cree depuis le conteneur" > /data/conteneur.txt'
```

Vérifions le fichier depuis le serveur hôte :

```bash
cat /srv/formation-docker/data/conteneur.txt
```

Résultat attendu :

```text
Fichier cree depuis le conteneur
```

Le fichier créé dans le conteneur est
directement enregistré dans le répertoire
du serveur hôte.

#### 6.6.3 Modifier un fichier depuis le conteneur

```bash
docker exec stockage-bind1 sh -c \
    'echo "Modification depuis le conteneur" >> /data/formation.txt'
```

Vérifions le contenu depuis le serveur :

```bash
cat /srv/formation-docker/data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
Modification depuis le serveur hote
Modification depuis le conteneur
```

#### 6.6.4 Architecture des accès aux données

```mermaid
flowchart TD
    A["Administrateur du serveur"]
    B["Application dans le conteneur"]

    C["/srv/formation-docker/data"]
    D["/data"]

    E["Mêmes données"]
    F["formation.txt"]
    G["conteneur.txt"]

    A <-->|Lecture / Écriture| C
    B <-->|Lecture / Écriture| D

    C <--> E
    D <--> E

    E --> F
    E --> G

    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C host
    class B,D container
    class E,F,G data
```

#### 6.6.5 Vérifier les propriétaires des fichiers

Depuis le serveur hôte :

```bash
ls -ln /srv/formation-docker/data/
```

Depuis le conteneur :

```bash
docker exec stockage-bind1 ls -ln /data
```

L'option `-n` permet d'afficher les
identifiants numériques des utilisateurs
et des groupes.

Dans un environnement Docker classique
sans remappage des utilisateurs, un fichier
créé par root dans le conteneur peut
également appartenir à root sur l'hôte.

| Origine du fichier | Propriétaire possible |
|---|---|
| Serveur hôte | UID de l'utilisateur courant |
| Conteneur exécuté en root | UID 0 |
| Conteneur exécuté avec un utilisateur dédié | UID de cet utilisateur |

Les permissions sont déterminées notamment
par les UID, les GID et les droits du
système de fichiers.

!!! warning "Gestion des propriétaires"
    Un conteneur exécuté avec l'utilisateur
    root peut créer des fichiers appartenant
    à root sur le serveur hôte.

    Cela peut provoquer des difficultés
    lors de la modification de ces fichiers
    par un utilisateur non privilégié.

    Le comportement peut être différent
    avec Docker rootless ou user namespace
    remapping.

    Nous approfondirons cette problématique
    dans la section consacrée aux permissions
    et aux droits d'accès.

#### 6.6.6 Observer les modifications avec docker diff

```bash
docker diff stockage-bind1
```

La commande `docker diff` permet d'observer
les modifications de la couche d'écriture
du conteneur.

Les modifications effectuées dans les
fichiers du Bind Mount ne sont pas
enregistrées dans cette couche.

Le point de montage lui-même peut
apparaître dans le résultat, mais pas
les modifications de contenu du stockage
externe en tant que telles.

#### 6.6.7 Synthèse des opérations

| Opération | Serveur hôte | Conteneur |
|---|---|---|
| Création d'un fichier depuis l'hôte | Visible | Visible |
| Modification depuis l'hôte | Visible | Visible |
| Création depuis le conteneur | Visible | Visible |
| Modification depuis le conteneur | Visible | Visible |
| Suppression d'un fichier partagé | Répercutée | Répercutée |

Ces opérations supposent que le montage
et les permissions autorisent l'écriture.

!!! danger "Modification des données de l'hôte"
    Un conteneur disposant d'un Bind Mount
    en lecture et en écriture peut modifier
    ou supprimer les fichiers du répertoire
    source sur le serveur hôte.

    Il est donc important de limiter les
    chemins montés et les droits accordés
    aux conteneurs.


### 6.7 Persistance des données avec un Bind Mount

Comme pour les volumes Docker, les données
d'un Bind Mount sont indépendantes de la
couche d'écriture du conteneur.

#### 6.7.1 Arrêter le conteneur

```bash
docker stop stockage-bind1
```

Vérifions les fichiers depuis le serveur :

```bash
ls -lah /srv/formation-docker/data/
```

Les fichiers sont toujours présents.

#### 6.7.2 Supprimer le conteneur

```bash
docker rm stockage-bind1
```

Vérifions que le conteneur a été supprimé :

```bash
docker ps -a
```

Vérifions les données :

```bash
cat /srv/formation-docker/data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
Modification depuis le serveur hote
Modification depuis le conteneur
```

La suppression du conteneur n'entraîne
pas la suppression des fichiers présents
dans le répertoire source.

#### 6.7.3 Créer un nouveau conteneur

```bash
docker run -dit \
    --name stockage-bind2 \
    -v /srv/formation-docker/data:/data \
    alpine:latest sh
```

Vérifions les fichiers :

```bash
docker exec stockage-bind2 ls -lah /data
```

Affichons le contenu du fichier :

```bash
docker exec stockage-bind2 cat /data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
Modification depuis le serveur hote
Modification depuis le conteneur
```

Le nouveau conteneur accède aux données
existantes du serveur hôte.

#### 6.7.4 Architecture du cycle de vie

```mermaid
flowchart TD
    A["Conteneur stockage-bind1"]
    B["docker stop"]
    C["docker rm"]
    D["Ancien conteneur supprimé"]

    E["/srv/formation-docker/data"]
    F["formation.txt"]
    G["conteneur.txt"]

    H["docker run"]
    I["Nouveau conteneur stockage-bind2"]

    A --> B
    B --> C
    C --> D

    A <-->|Ancien montage| E

    E --> F
    E --> G

    H --> I
    I <-->|Nouveau montage| E

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef deleted fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef command fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,I container
    class D deleted
    class E,F,G data
    class B,C,H command
```

Les données restent sur le serveur hôte
pendant toutes les étapes du cycle de vie
du conteneur.

#### 6.7.5 Comparaison de la persistance

| Opération | Couche d'écriture | Volume Docker | Bind Mount |
|---|---|---|---|
| Arrêt du conteneur | Conservée | Conservé | Conservé |
| Redémarrage | Conservée | Conservé | Conservé |
| Suppression classique du conteneur | Supprimée | Conservé | Conservé |
| Recréation avec la même source de stockage | Non récupérée | Récupéré | Récupéré |
| Suppression des données sources | Non applicable | Données perdues | Données perdues |

!!! success "À retenir"
    Un Bind Mount permet de conserver
    les données indépendamment du cycle
    de vie du conteneur.

    La suppression du conteneur ne supprime
    pas le répertoire source du serveur hôte.

    Pour retrouver les données, il suffit
    de monter de nouveau le même chemin
    dans un autre conteneur.





### 6.8 Monter un répertoire avec l'option --mount

Dans les sections précédentes, nous avons utilisé
l'option `-v` pour créer des Bind Mounts.

Docker propose également l'option `--mount`,
qui permet de déclarer les paramètres du
montage de manière plus explicite.

#### 6.8.1 Syntaxe générale

```text
--mount type=bind,source=CHEMIN_HOTE,target=CHEMIN_CONTENEUR
```

| Paramètre | Description |
|---|---|
| type=bind | Indique qu'il s'agit d'un Bind Mount. |
| source | Chemin source sur le serveur hôte. |
| target | Point de montage dans le conteneur. |
| readonly | Option permettant un montage en lecture seule. |
| bind-propagation | Définit la propagation des montages. |

#### 6.8.2 Créer un conteneur avec --mount

Réutilisons le répertoire créé précédemment :

```text
/srv/formation-docker/data
```

Créons un nouveau conteneur :

```bash
docker run -dit \
    --name stockage-bind3 \
    --mount type=bind,source=/srv/formation-docker/data,target=/data \
    alpine:latest sh
```

Vérifions le contenu du répertoire :

```bash
docker exec stockage-bind3 ls -lah /data
```

Affichons le fichier créé précédemment :

```bash
docker exec stockage-bind3 cat /data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
Modification depuis le serveur hote
Modification depuis le conteneur
```

Le conteneur accède aux mêmes données que
le conteneur `stockage-bind2`.

#### 6.8.3 Inspecter le montage

```bash
docker inspect stockage-bind3 \
    --format '{{json .Mounts}}' | jq .
```

Exemple de résultat :

```json
[
    {
        "Type": "bind",
        "Source": "/srv/formation-docker/data",
        "Destination": "/data",
        "Mode": "",
        "RW": true,
        "Propagation": "rprivate"
    }
]
```

Les informations essentielles du montage
sont identiques à celles obtenues avec
l'option `-v`.

#### 6.8.4 Architecture des deux montages

```mermaid
flowchart TD
    subgraph HOST["Serveur hôte"]
        A["/srv/formation-docker/data"]
        B["formation.txt"]
        C["conteneur.txt"]

        A --> B
        A --> C
    end

    subgraph CT1["Conteneur stockage-bind2"]
        D["Option -v"]
        E["/data"]

        D --> E
    end

    subgraph CT2["Conteneur stockage-bind3"]
        F["Option --mount"]
        G["/data"]

        F --> G
    end

    E <-->|Lecture / Écriture| A
    G <-->|Lecture / Écriture| A

    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A host
    class D,E,F,G container
    class B,C data
```

Les deux conteneurs accèdent au même
répertoire du serveur hôte.

Les données ne sont pas dupliquées.

#### 6.8.5 Comparer les deux syntaxes

Avec l'option `-v` :

```bash
docker run -dit \
    --name exemple-v \
    -v /srv/formation-docker/data:/data \
    alpine:latest sh
```

Avec l'option `--mount` :

```bash
docker run -dit \
    --name exemple-mount \
    --mount type=bind,source=/srv/formation-docker/data,target=/data \
    alpine:latest sh
```

| Caractéristique | -v | --mount |
|---|---|---|
| Syntaxe | Courte | Explicite |
| Type de montage | Déduit de la source | Déclaré explicitement |
| Lecture seule | `:ro` | `readonly` |
| Propagation | Options supplémentaires | `bind-propagation` |
| Lisibilité | Simple pour les petits montages | Adaptée aux configurations complexes |
| Automatisation | Possible | Particulièrement adaptée |

!!! tip "Bonne pratique DevOps"
    L'option `--mount` est particulièrement
    intéressante dans les scripts de déploiement.

    Elle permet d'identifier explicitement
    le type de montage, sa source, sa destination
    et ses différentes options.


### 6.9 Monter un Bind Mount en lecture seule

Par défaut, un Bind Mount est monté
en lecture et en écriture.

Cela signifie que le conteneur peut
modifier les fichiers du serveur hôte,
si les permissions du système de fichiers
l'autorisent.

Dans certaines situations, une application
doit uniquement consulter les données.

Docker permet alors de monter le chemin
source en lecture seule.

#### 6.9.1 Cas d'utilisation

Les montages en lecture seule sont
notamment adaptés aux éléments suivants :

- Fichiers de configuration.
- Certificats TLS.
- Contenus web statiques.
- Fichiers de référence.
- Données utilisées pour générer des rapports.
- Fichiers consultés par plusieurs applications.

#### 6.9.2 Montage en lecture seule avec -v

```bash
docker run -dit \
    --name stockage-bind-ro \
    -v /srv/formation-docker/data:/data:ro \
    alpine:latest sh
```

L'option `ro` signifie Read Only.

Elle interdit les modifications à travers
ce montage.

#### 6.9.3 Montage en lecture seule avec --mount

```bash
docker run -dit \
    --name stockage-bind-mount-ro \
    --mount type=bind,source=/srv/formation-docker/data,target=/data,readonly \
    alpine:latest sh
```

L'option `readonly` permet d'obtenir
un comportement équivalent.

#### 6.9.4 Vérifier la configuration du montage

```bash
docker inspect stockage-bind-ro \
    --format '{{json .Mounts}}' | jq .
```

Exemple de résultat :

```json
[
    {
        "Type": "bind",
        "Source": "/srv/formation-docker/data",
        "Destination": "/data",
        "Mode": "ro",
        "RW": false,
        "Propagation": "rprivate"
    }
]
```

Le champ suivant confirme que le montage
n'autorise pas l'écriture :

```json
"RW": false
```

#### 6.9.5 Vérifier la lecture des données

```bash
docker exec stockage-bind-ro cat /data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
Modification depuis le serveur hote
Modification depuis le conteneur
```

La lecture reste autorisée.

#### 6.9.6 Essayer de créer un fichier

```bash
docker exec stockage-bind-ro touch /data/test-ro.txt
```

Résultat attendu :

```text
touch: /data/test-ro.txt: Read-only file system
```

Le conteneur ne peut pas créer de fichier
dans le répertoire monté.

#### 6.9.7 Essayer de modifier un fichier

```bash
docker exec stockage-bind-ro sh -c \
    'echo "Nouvelle modification" >> /data/formation.txt'
```

Résultat attendu :

```text
Read-only file system
```

Le montage interdit également la
modification des fichiers existants.

#### 6.9.8 Essayer de supprimer un fichier

```bash
docker exec stockage-bind-ro rm /data/conteneur.txt
```

Résultat attendu :

```text
rm: can't remove '/data/conteneur.txt': Read-only file system
```

Les données du serveur hôte sont protégées
contre les suppressions effectuées à travers
ce montage.

#### 6.9.9 Vérifier le montage au niveau Linux

```bash
docker exec stockage-bind-ro \
    sh -c "mount | grep ' /data '"
```

Les options du montage doivent notamment
indiquer le mode suivant :

```text
ro
```

| Option | Signification |
|---|---|
| rw | Lecture et écriture. |
| ro | Lecture seule. |

#### 6.9.10 Modifier les données depuis le serveur hôte

Un Bind Mount en lecture seule ne rend
pas le répertoire source immuable.

L'administrateur du serveur peut toujours
modifier les fichiers, si ses permissions
le permettent.

Depuis le serveur hôte :

```bash
echo "Modification autorisee depuis le serveur" \
    >> /srv/formation-docker/data/formation.txt
```

Vérifions le contenu depuis le conteneur
en lecture seule :

```bash
docker exec stockage-bind-ro cat /data/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur hote
Modification depuis le serveur hote
Modification depuis le conteneur
Modification autorisee depuis le serveur
```

Le conteneur peut consulter les nouvelles
données, mais il ne peut pas les modifier
à travers son montage en lecture seule.

#### 6.9.11 Architecture des accès

```mermaid
flowchart TD
    A["Administrateur du serveur"]
    B["Conteneur stockage-bind2"]
    C["Conteneur stockage-bind-ro"]

    D["/data - RW"]
    E["/data - RO"]

    F["/srv/formation-docker/data"]
    G["formation.txt"]
    H["conteneur.txt"]

    A <-->|Lecture / Écriture| F

    B --> D
    D <-->|Lecture / Écriture| F

    C --> E
    F -->|Lecture uniquement| E

    F --> G
    F --> H

    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef rw fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef ro fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A host
    class B,D rw
    class C,E ro
    class F,G,H data
```

#### 6.9.12 Comparaison des permissions

| Opération | Montage RW | Montage RO |
|---|---|---|
| Lire un fichier | Oui | Oui |
| Créer un fichier | Oui | Non |
| Modifier un fichier | Oui | Non |
| Supprimer un fichier | Oui | Non |
| Créer un répertoire | Oui | Non |
| Consulter les modifications de l'hôte | Oui | Oui |

Les opérations autorisées restent soumises
aux permissions du système de fichiers.

!!! warning "Périmètre de la protection"
    Le mode lecture seule protège les données
    contre les écritures effectuées à travers
    le montage concerné.

    Il ne protège pas les données contre
    les modifications effectuées depuis
    le serveur hôte ou depuis un autre
    montage en lecture et en écriture.

    La protection des éventuels sous-montages
    dépend également du noyau Linux et des
    options de montage utilisées.

!!! success "À retenir"
    Il est recommandé de monter les fichiers
    et répertoires en lecture seule lorsqu'une
    application n'a pas besoin de les modifier.

    Cette approche respecte le principe
    du moindre privilège.


### 6.10 Monter un fichier individuel

Contrairement aux volumes Docker classiques,
les Bind Mounts permettent de monter
directement un fichier individuel.

Il n'est donc pas nécessaire de rendre
accessible un répertoire complet lorsqu'une
application utilise uniquement un fichier.

#### 6.10.1 Cas d'utilisation

| Application | Fichier à monter |
|---|---|
| Nginx | nginx.conf |
| Prometheus | prometheus.yml |
| Grafana | grafana.ini |
| Apache | httpd.conf |
| Application Python | config.ini |
| Reverse Proxy | Fichier de configuration TLS |

#### 6.10.2 Préparer un fichier de configuration

Créons un répertoire dédié sur le serveur :

```bash
sudo mkdir -p /srv/formation-docker/config
```

Attribuons les droits à l'utilisateur courant :

```bash
sudo chown "$(id -u):$(id -g)" \
    /srv/formation-docker/config
```

Créons un fichier de configuration :

```bash
cat > /srv/formation-docker/config/application.conf <<'EOF'
APP_NAME=NdiayeTecSolutions
APP_ENV=production
APP_PORT=8080
DEBUG=false
EOF
```

Vérifions son contenu :

```bash
cat /srv/formation-docker/config/application.conf
```

Résultat attendu :

```text
APP_NAME=NdiayeTecSolutions
APP_ENV=production
APP_PORT=8080
DEBUG=false
```

#### 6.10.3 Monter le fichier avec -v

```bash
docker run -dit \
    --name stockage-bind-fichier \
    -v /srv/formation-docker/config/application.conf:/etc/application.conf:ro \
    alpine:latest sh
```

Dans cet exemple :

| Élément | Valeur |
|---|---|
| Source | /srv/formation-docker/config/application.conf |
| Destination | /etc/application.conf |
| Type | Bind Mount |
| Mode | Lecture seule |

#### 6.10.4 Vérifier le fichier dans le conteneur

```bash
docker exec stockage-bind-fichier \
    cat /etc/application.conf
```

Résultat attendu :

```text
APP_NAME=NdiayeTecSolutions
APP_ENV=production
APP_PORT=8080
DEBUG=false
```

Le fichier est accessible directement
depuis le conteneur.

#### 6.10.5 Inspecter le montage

```bash
docker inspect stockage-bind-fichier \
    --format '{{json .Mounts}}' | jq .
```

Exemple de résultat :

```json
[
    {
        "Type": "bind",
        "Source": "/srv/formation-docker/config/application.conf",
        "Destination": "/etc/application.conf",
        "Mode": "ro",
        "RW": false,
        "Propagation": "rprivate"
    }
]
```

#### 6.10.6 Monter le fichier avec --mount

```bash
docker run -dit \
    --name stockage-bind-fichier2 \
    --mount type=bind,source=/srv/formation-docker/config/application.conf,target=/etc/application.conf,readonly \
    alpine:latest sh
```

Les deux syntaxes permettent de monter
le même fichier individuel.

#### 6.10.7 Architecture du montage d'un fichier

```mermaid
flowchart TD
    subgraph HOST["Serveur hôte"]
        A["/srv/formation-docker/config"]
        B["application.conf"]
        C["autre-fichier.conf"]

        A --> B
        A --> C
    end

    subgraph CT["Conteneur Docker"]
        D["/etc"]
        E["application.conf"]
        F["Application"]

        D --> E
        F --> E
    end

    B -->|Bind Mount RO| E

    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef file fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef private fill:#f1f5f9,stroke:#64748b,color:#334155

    class A host
    class D,F container
    class B,E file
    class C private
```

Seul le fichier `application.conf`
est rendu accessible par ce montage.

Les autres fichiers du répertoire source
ne sont pas exposés par ce Bind Mount.

#### 6.10.8 Modifier le fichier depuis le serveur

```bash
echo "LOG_LEVEL=INFO" \
    >> /srv/formation-docker/config/application.conf
```

Vérifions son contenu :

```bash
docker exec stockage-bind-fichier \
    cat /etc/application.conf
```

Résultat attendu :

```text
APP_NAME=NdiayeTecSolutions
APP_ENV=production
APP_PORT=8080
DEBUG=false
LOG_LEVEL=INFO
```

La modification est visible depuis
le conteneur.

!!! warning "Remplacement d'un fichier monté"
    Certains éditeurs remplacent un fichier
    par un nouveau fichier lors de
    l'enregistrement.

    Lorsqu'un fichier individuel est monté,
    le conteneur peut continuer à accéder
    à l'ancien inode.

    Dans cette situation, il peut être
    nécessaire de recréer le montage,
    par exemple en recréant le conteneur.

    Monter le répertoire parent constitue
    une autre solution lorsque les fichiers
    sont régulièrement remplacés.

#### 6.10.9 Rechargement de la configuration

La modification d'un fichier de configuration
sur le serveur hôte ne signifie pas que
l'application recharge automatiquement
sa configuration.

Il faut distinguer :

- La modification du fichier.
- La visibilité du fichier dans le conteneur.
- Le rechargement de la configuration par
  l'application.

Selon l'application, il peut être nécessaire
d'effectuer un rechargement ou un redémarrage.

!!! tip "Bonne pratique"
    Lorsqu'une application nécessite un seul
    fichier de configuration, monter uniquement
    ce fichier permet de limiter les données
    exposées au conteneur.


### 6.11 Comportement avec un chemin source inexistant

Les options `-v` et `--mount` présentent
une différence importante lorsqu'un chemin
source n'existe pas sur le serveur hôte.

Cette différence peut être à l'origine
d'erreurs lors des déploiements.

#### 6.11.1 Préparer un chemin inexistant

Utilisons le chemin suivant :

```text
/srv/formation-docker/source-inexistante
```

Vérifions son existence :

```bash
test -e /srv/formation-docker/source-inexistante \
    && echo "Le chemin existe" \
    || echo "Le chemin n'existe pas"
```

Résultat attendu pour cet exemple :

```text
Le chemin n'existe pas
```

#### 6.11.2 Utiliser --mount avec un chemin inexistant

```bash
docker run -dit \
    --name stockage-bind-erreur \
    --mount type=bind,source=/srv/formation-docker/source-inexistante,target=/data \
    alpine:latest sh
```

Résultat attendu :

```text
docker: Error response from daemon:
invalid mount config for type "bind":
bind source path does not exist:
 /srv/formation-docker/source-inexistante
```

Le message exact peut varier selon
la version de Docker.

Par défaut, Docker refuse le montage
lorsque le chemin source n'existe pas.

#### 6.11.3 Utiliser -v avec un chemin inexistant

```bash
docker run -dit \
    --name stockage-bind-auto \
    -v /srv/formation-docker/source-inexistante:/data \
    alpine:latest sh
```

Dans ce cas, Docker crée automatiquement
le chemin source sous forme de répertoire,
si les permissions le permettent.

Vérifions depuis le serveur :

```bash
ls -ld /srv/formation-docker/source-inexistante
```

Exemple de résultat :

```text
drwxr-xr-x 2 root root 4096 /srv/formation-docker/source-inexistante
```

Vérifions depuis le conteneur :

```bash
docker exec stockage-bind-auto ls -lah /data
```

Le répertoire monté est initialement vide.

#### 6.11.4 Architecture des deux comportements

```mermaid
flowchart TD
    A["Chemin source inexistant"]

    B["Option -v"]
    C["Option --mount"]

    D["Création automatique du répertoire"]
    E["Erreur par défaut"]

    F["Conteneur démarré avec un répertoire vide"]
    G["Montage refusé"]

    A --> B
    A --> C

    B --> D
    D --> F

    C --> E
    E --> G

    classDef source fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef command fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A source
    class B,C command
    class D,F success
    class E,G error
```

#### 6.11.5 Risque lors du montage d'un fichier

Supposons que nous souhaitions monter
un fichier de configuration Nginx :

```text
/srv/nginx/nginx.conf
```

Si ce fichier n'existe pas et que nous
utilisons l'option `-v`, Docker peut créer
un répertoire portant le nom `nginx.conf`.

Le montage peut alors échouer si la
destination attend un fichier.

Une erreur de ce type peut apparaître :

```text
Are you trying to mount a directory onto a file
(or vice-versa)?
```

Ce problème peut notamment être provoqué
par une erreur de saisie dans le chemin source.

#### 6.11.6 Vérifier le type du chemin source

Pour vérifier qu'un fichier existe :

```bash
test -f /srv/formation-docker/config/application.conf \
    && echo "Fichier valide" \
    || echo "Fichier absent ou invalide"
```

Pour vérifier qu'un répertoire existe :

```bash
test -d /srv/formation-docker/data \
    && echo "Repertoire valide" \
    || echo "Repertoire absent ou invalide"
```

La commande `stat` permet également
d'obtenir davantage d'informations :

```bash
stat /srv/formation-docker/config/application.conf
```

#### 6.11.7 Comparaison des comportements

| Situation | -v | --mount |
|---|---|---|
| Répertoire source existant | Montage | Montage |
| Fichier source existant | Montage | Montage |
| Chemin source inexistant | Création d'un répertoire | Erreur par défaut |
| Erreur dans le chemin source | Peut créer un répertoire inattendu | Généralement détectée immédiatement |
| Validation avant déploiement | Recommandée | Recommandée |

Ce tableau décrit le comportement
par défaut des deux syntaxes.

#### 6.11.8 Méthodologie de diagnostic

```mermaid
flowchart TD
    A["Erreur de Bind Mount"]
    B{"Le chemin source existe ?"}
    C["Corriger ou créer le chemin"]
    D{"Le type fichier ou répertoire est correct ?"}
    E["Corriger le type de source"]
    F{"Les permissions sont correctes ?"}
    G["Corriger les permissions"]
    H["Vérifier la destination"]
    I["Relancer le déploiement"]

    A --> B

    B -->|Non| C
    B -->|Oui| D

    D -->|Non| E
    D -->|Oui| F

    F -->|Non| G
    F -->|Oui| H

    C --> I
    E --> I
    G --> I
    H --> I

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef correction fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,H process
    class B,D,F decision
    class C,E,G correction
    class I success
```

!!! tip "Bonne pratique en production"
    Il est recommandé de vérifier l'existence
    et le type des chemins sources avant
    le déploiement d'un conteneur.

    L'utilisation de `--mount` facilite
    également la détection des erreurs
    de configuration.


### 6.12 Masquage des fichiers existants

Lorsqu'un Bind Mount est monté sur un
répertoire contenant déjà des fichiers
dans une image Docker, les fichiers
initialement présents deviennent
inaccessibles à travers ce chemin.

Ils ne sont pas nécessairement supprimés.

Ils sont masqués par le montage.

#### 6.12.1 Comprendre le principe

Prenons l'exemple d'une image Nginx.

Cette image contient par défaut des
fichiers web dans le répertoire :

```text
/usr/share/nginx/html
```

Si nous montons un répertoire vide
du serveur hôte sur cette destination,
le conteneur ne verra plus les fichiers
initialement présents à cet emplacement.

#### 6.12.2 Observer le contenu original de l'image

```bash
docker run --rm \
    nginx:alpine \
    ls -lah /usr/share/nginx/html
```

Exemple de fichiers présents :

```text
50x.html
index.html
```

Ces fichiers sont fournis par l'image
Nginx.

#### 6.12.3 Créer un répertoire vide sur le serveur

```bash
sudo mkdir -p /srv/formation-docker/site-web
```

Attribuons les droits à l'utilisateur courant :

```bash
sudo chown "$(id -u):$(id -g)" \
    /srv/formation-docker/site-web
```

Vérifions le contenu :

```bash
ls -la /srv/formation-docker/site-web
```

Le répertoire doit être vide pour
cette démonstration.

#### 6.12.4 Monter le répertoire vide dans Nginx

```bash
docker run -d \
    --name nginx-bind \
    -p 127.0.0.1:8085:80 \
    --mount type=bind,source=/srv/formation-docker/site-web,target=/usr/share/nginx/html,readonly \
    nginx:alpine
```

Le port 8085 est publié uniquement
sur l'interface locale du serveur.

Vérifions le contenu du répertoire :

```bash
docker exec nginx-bind \
    ls -lah /usr/share/nginx/html
```

Résultat attendu :

```text
.
..
```

Les fichiers `index.html` et `50x.html`
de l'image ne sont plus visibles
à travers le point de montage.

#### 6.12.5 Architecture avant et après le montage

```mermaid
flowchart TD
    subgraph BEFORE["Avant le Bind Mount"]
        A["Image Nginx"]
        B["/usr/share/nginx/html"]
        C["index.html"]
        D["50x.html"]

        A --> B
        B --> C
        B --> D
    end

    subgraph AFTER["Après le Bind Mount"]
        E["Conteneur Nginx"]
        F["/usr/share/nginx/html"]
        G["/srv/formation-docker/site-web"]
        H["Répertoire vide"]
        I["Fichiers originaux masqués"]

        E --> F
        F <-->|Bind Mount| G
        G --> H
        F -.-> I
    end

    classDef image fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef hidden fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A image
    class B,E,F container
    class G,H host
    class C,D data
    class I hidden
```

#### 6.12.6 Vérifier le fonctionnement de Nginx

Depuis le serveur hôte :

```bash
curl -I http://127.0.0.1:8085
```

Avec la configuration Nginx par défaut
et un répertoire vide, le résultat
attendu est généralement :

```text
HTTP/1.1 403 Forbidden
```

Nginx fonctionne, mais il ne trouve
pas de fichier d'index à servir.

L'affichage du contenu du répertoire
est désactivé par défaut.

#### 6.12.7 Créer une page web depuis le serveur hôte

```bash
cat > /srv/formation-docker/site-web/index.html <<'EOF'
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>NdiayeTecSolutions</title>
</head>
<body>
    <h1>Formation Docker</h1>
    <h2>Gestion des Bind Mounts</h2>
    <p>Cette page est stockee sur le serveur hote.</p>
</body>
</html>
EOF
```

Vérifions le fichier depuis le conteneur :

```bash
docker exec nginx-bind \
    cat /usr/share/nginx/html/index.html
```

Testons de nouveau le serveur web :

```bash
curl -I http://127.0.0.1:8085
```

Résultat attendu :

```text
HTTP/1.1 200 OK
```

Affichons le contenu de la page :

```bash
curl http://127.0.0.1:8085
```

Nginx sert désormais le fichier HTML
présent sur le serveur hôte.

#### 6.12.8 Modifier la page sans reconstruire l'image

Depuis le serveur hôte :

```bash
sed -i 's/Gestion des Bind Mounts/Stockage persistant Docker/' \
    /srv/formation-docker/site-web/index.html
```

Vérifions la modification :

```bash
curl http://127.0.0.1:8085
```

Extrait du résultat attendu :

```html
<h2>Stockage persistant Docker</h2>
```

La modification du fichier HTML est
visible sans reconstruire l'image
ni redémarrer le conteneur.

#### 6.12.9 Retrouver les fichiers originaux de l'image

Créons un conteneur temporaire sans
Bind Mount :

```bash
docker run --rm \
    nginx:alpine \
    ls -lah /usr/share/nginx/html
```

Les fichiers originaux de l'image
sont de nouveau visibles.

Cela confirme que le Bind Mount
n'a pas supprimé les fichiers de
l'image Docker.

Il a uniquement masqué leur accès
dans le conteneur utilisant le montage.

#### 6.12.10 Comparaison avec un volume Docker

Lorsqu'un volume Docker vide est monté
sur un répertoire contenant des fichiers,
Docker copie normalement les fichiers
existants vers le volume.

Ce comportement peut être désactivé
avec l'option `volume-nocopy`.

Un Bind Mount ne réalise pas cette
copie initiale.

| Comportement | Volume Docker vide | Bind Mount vide |
|---|---|---|
| Copie initiale des fichiers de l'image | Oui, par défaut | Non |
| Fichiers de l'image masqués par le montage | Oui | Oui |
| Initialisation automatique du stockage | Oui, par défaut | Non |
| Modification de l'image originale | Non | Non |

#### Architecture comparative

```mermaid
flowchart TD
    A["Image Docker contenant index.html"]

    B["Volume Docker vide"]
    C["Bind Mount vide"]

    D["Copie initiale de index.html"]
    E["Aucune copie automatique"]

    F["Fichier disponible dans le volume"]
    G["Répertoire monté initialement vide"]

    A --> B
    A --> C

    B --> D
    D --> F

    C --> E
    E --> G

    classDef image fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e

    class A image
    class B,D,F volume
    class C,E,G bind
```

#### 6.12.11 Diagnostic en environnement professionnel

Lorsqu'une application ne retrouve plus
ses fichiers après le démarrage d'un
conteneur, il faut notamment vérifier :

- Les montages déclarés dans le conteneur.
- Le chemin source sur le serveur hôte.
- Le contenu du répertoire source.
- Le point de montage dans le conteneur.
- Les permissions des fichiers.
- Le contenu original de l'image.

Commandes utiles :

```bash
docker inspect nginx-bind \
    --format '{{json .Mounts}}' | jq .
```

```bash
ls -lah /srv/formation-docker/site-web
```

```bash
docker exec nginx-bind \
    ls -lah /usr/share/nginx/html
```

```bash
docker logs nginx-bind
```

```bash
curl -I http://127.0.0.1:8085
```

!!! warning "Attention"
    Monter un répertoire vide sur un
    répertoire important d'une application
    peut empêcher son fonctionnement.

    Il faut vérifier le contenu et le rôle
    du répertoire cible avant de déclarer
    un Bind Mount.

#### 6.12.12 Conclusion

Le montage d'un fichier ou d'un répertoire
sur une destination existante peut masquer
les données initialement présentes.

Nous devons retenir que :

- Un Bind Mount ne fusionne pas les fichiers.
- Un Bind Mount ne copie pas automatiquement
  les fichiers de l'image vers le serveur.
- Les fichiers originaux de l'image ne sont
  pas supprimés par le montage.
- Le contenu visible dépend du chemin source.
- Les modifications du contenu web peuvent
  être effectuées sans reconstruire l'image.
- Un montage incorrect peut empêcher
  une application de fonctionner.

!!! success "À retenir"
    Un Bind Mount remplace la vue du contenu
    accessible à travers le point de montage.

    Il est indispensable de comprendre
    ce comportement avant de monter des
    répertoires applicatifs en production.





### 6.13 Cas d'utilisation en environnement professionnel

Les Bind Mounts sont régulièrement utilisés
dans les environnements de développement,
d'intégration et de production.

Ils permettent notamment de séparer
les fichiers de configuration, le code
source et certaines données du cycle
de vie des conteneurs.

#### 6.13.1 Utilisation avec Nginx

Nginx est un serveur web pouvant également
être utilisé comme reverse proxy.

Dans un environnement conteneurisé,
nous pouvons utiliser des Bind Mounts
pour externaliser :

- Les fichiers de configuration.
- Les configurations des virtual hosts.
- Les contenus web statiques.
- Les certificats TLS.

L'objectif est de pouvoir administrer
ces fichiers indépendamment de l'image Docker.

#### Organisation des répertoires

```text
/srv/nginx/
├── conf.d/
│   └── default.conf
└── html/
    └── index.html
```

#### Préparer les répertoires

```bash
sudo mkdir -p /srv/nginx/{conf.d,html}

sudo chown "$(id -u):$(id -g)" \
    /srv/nginx/conf.d \
    /srv/nginx/html
```

#### Créer une configuration Nginx

```bash
cat > /srv/nginx/conf.d/default.conf <<'EOF'
server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

#### Créer une page web

```bash
cat > /srv/nginx/html/index.html <<'EOF'
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>NdiayeTecSolutions</title>
</head>
<body>
    <h1>Formation Docker</h1>
    <p>Nginx avec des Bind Mounts.</p>
</body>
</html>
EOF
```

#### Déployer le conteneur Nginx

```bash
docker run -d \
    --name nginx-production \
    --restart unless-stopped \
    -p 127.0.0.1:8086:80 \
    --mount type=bind,source=/srv/nginx/conf.d,target=/etc/nginx/conf.d,readonly \
    --mount type=bind,source=/srv/nginx/html,target=/usr/share/nginx/html,readonly \
    nginx:alpine
```

Dans cet exemple, nous utilisons deux
Bind Mounts en lecture seule.

| Source sur l'hôte | Destination dans le conteneur | Mode |
|---|---|---|
| /srv/nginx/conf.d | /etc/nginx/conf.d | RO |
| /srv/nginx/html | /usr/share/nginx/html | RO |

Nginx peut consulter sa configuration
et servir les fichiers HTML sans pouvoir
modifier ces répertoires à travers
les montages.

#### Architecture du déploiement

```mermaid
flowchart TD
    A["Client HTTP"]
    B["Serveur hôte - Port 8086"]
    
    subgraph CT["Conteneur Nginx"]
        C["Nginx - Port 80"]
        D["/etc/nginx/conf.d"]
        E["/usr/share/nginx/html"]
        
        C --> D
        C --> E
    end

    subgraph HOST["Stockage du serveur hôte"]
        F["/srv/nginx/conf.d"]
        G["/srv/nginx/html"]
        H["default.conf"]
        I["index.html"]

        F --> H
        G --> I
    end

    A --> B
    B --> C

    D -->|Bind Mount RO| F
    E -->|Bind Mount RO| G

    classDef network fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B network
    class C,D,E container
    class F,G host
    class H,I data
```

#### Vérifier le fonctionnement

```bash
docker ps
```

```bash
docker exec nginx-production nginx -t
```

Résultat attendu :

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Testons le serveur web :

```bash
curl -I http://127.0.0.1:8086
```

Résultat attendu :

```text
HTTP/1.1 200 OK
```

#### Modifier la configuration Nginx

La configuration étant stockée sur
le serveur hôte, nous pouvons la modifier
sans reconstruire l'image Docker.

```bash
nano /srv/nginx/conf.d/default.conf
```

Après modification, il est recommandé
de vérifier la syntaxe avant de recharger
la configuration.

```bash
docker exec nginx-production nginx -t
```

Nous pouvons également combiner
la validation et le rechargement :

```bash
docker exec nginx-production nginx -t && \
docker exec nginx-production nginx -s reload
```

Le rechargement est effectué uniquement
si la validation de la configuration
réussit.

!!! tip "Administration d'un reverse proxy"
    Cette architecture permet de gérer
    les configurations Nginx depuis
    le serveur hôte sans reconstruire
    l'image à chaque modification.

    Les fichiers de configuration peuvent
    également être gérés avec Git et
    déployés avec Ansible.

!!! note "Exemple de formation"
    Le port HTTP est publié uniquement
    sur l'adresse locale 127.0.0.1.

    Un véritable déploiement en production
    nécessite également une configuration
    réseau, TLS et de sécurité adaptée.


#### 6.13.2 Utilisation avec Django en développement

Django est un framework Python permettant
de développer des applications web.

Dans un environnement de développement,
le code source est régulièrement modifié.

Sans Bind Mount, si le code source est
intégré directement dans l'image Docker,
une modification peut nécessiter
la reconstruction de cette image.

Avec un Bind Mount, le développeur
peut modifier les fichiers depuis
le serveur hôte.

Les modifications deviennent directement
accessibles depuis le conteneur.

#### Organisation du projet Django

```text
django/
├── Dockerfile
├── requirements.txt
├── manage.py
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── formations/
    ├── models.py
    ├── views.py
    └── migrations/
```

Cet exemple suppose qu'un projet Django
fonctionnel existe déjà et que ses
dépendances sont déclarées dans le
fichier `requirements.txt`.

#### Exemple de Dockerfile

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

#### Construire l'image

Depuis la racine du projet Django :

```bash
docker build -t ndiaytech-django:dev .
```

#### Démarrer Django avec un Bind Mount

```bash
docker run -d \
    --name django-dev \
    -p 127.0.0.1:8082:8000 \
    --mount type=bind,source="$(pwd)",target=/app \
    ndiaytech-django:dev
```

Dans cet exemple :

| Élément | Valeur |
|---|---|
| Image | ndiaytech-django:dev |
| Source | Répertoire courant du projet |
| Destination | /app |
| Port hôte | 8082 |
| Port conteneur | 8000 |
| Mode | Lecture et écriture |

Le répertoire courant du serveur
est monté dans le répertoire `/app`
du conteneur.

Les fichiers présents dans l'image
sous `/app` sont masqués par le
contenu du projet sur le serveur hôte.

#### Architecture de développement

```mermaid
flowchart TD
    A["Développeur"]
    B["Éditeur de code"]

    subgraph HOST["Serveur hôte"]
        C["Projet Django"]
        D["manage.py"]
        E["models.py"]
        F["views.py"]
        G["settings.py"]

        C --> D
        C --> E
        C --> F
        C --> G
    end

    subgraph CT["Conteneur django-dev"]
        H["/app"]
        I["Python"]
        J["Serveur Django - Port 8000"]

        H --> I
        I --> J
    end

    K["Navigateur - Port 8082"]

    A --> B
    B -->|Modification du code| C

    C <-->|Bind Mount RW| H

    K --> J

    classDef developer fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,K developer
    class C host
    class D,E,F,G data
    class H,I,J container
```

#### Vérifier le contenu du projet

```bash
docker exec django-dev ls -lah /app
```

Vérifions la configuration du montage :

```bash
docker inspect django-dev \
    --format '{{json .Mounts}}' | jq .
```

Consultons les journaux applicatifs :

```bash
docker logs django-dev
```

Pour suivre les journaux en temps réel :

```bash
docker logs -f django-dev
```

#### Modifier le code source

Lorsqu'un développeur modifie un fichier
Python depuis le serveur hôte, la
modification devient accessible dans
le conteneur.

Par exemple :

```bash
nano formations/views.py
```

Le serveur de développement Django
dispose d'un mécanisme de rechargement
automatique du code Python.

Lorsque ce mécanisme est actif,
certaines modifications sont prises
en compte automatiquement.

Il n'est donc pas nécessaire de
reconstruire l'image Docker à chaque
modification du code source.

#### Limites de cette approche

Un Bind Mount ne remplace pas
la reconstruction d'une image lorsque
ses dépendances évoluent.

| Modification | Reconstruction généralement nécessaire |
|---|---|
| Code Python monté | Non |
| Template HTML monté | Non |
| Fichier CSS monté | Non |
| Dépendance Python | Oui |
| Dockerfile | Oui |
| Version de Python | Oui |
| Paquet système | Oui |

Les modifications des modèles Django
peuvent également nécessiter des
migrations de base de données.

```bash
docker exec django-dev python manage.py makemigrations
```

```bash
docker exec django-dev python manage.py migrate
```

!!! warning "Serveur de développement"
    La commande `python manage.py runserver`
    est destinée au développement.

    Elle ne doit pas être utilisée comme
    serveur applicatif de production.

    En production, il faut utiliser
    un serveur WSGI ou ASGI adapté,
    par exemple Gunicorn ou Uvicorn,
    selon l'architecture de l'application.


#### 6.13.3 Différence entre développement et production

Dans un environnement de développement,
nous cherchons principalement à faciliter
la modification et le test du code.

Dans un environnement de production,
nous cherchons principalement à garantir
la stabilité, la reproductibilité
et la sécurité des déploiements.

```mermaid
flowchart TD
    subgraph DEV["Environnement de développement"]
        A["Code source sur le serveur"]
        B["Bind Mount"]
        C["Conteneur Django"]
        D["Rechargement du code"]

        A --> B
        B --> C
        C --> D
    end

    subgraph PROD["Environnement de production"]
        E["Code source versionné"]
        F["Pipeline CI/CD"]
        G["Construction et test de l'image"]
        H["Registry Docker"]
        I["Conteneur applicatif"]
        J["Volume de données persistantes"]

        E --> F
        F --> G
        G --> H
        H --> I
        I <--> J
    end

    classDef development fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef pipeline fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,D development
    class E,F,G,H pipeline
    class C,I container
    class J storage
```

| Caractéristique | Développement | Production |
|---|---|---|
| Code source | Bind Mount | Intégré dans l'image |
| Modification du code | Directe | Nouveau déploiement |
| Image Docker | Peut évoluer fréquemment | Versionnée et testée |
| Rechargement automatique | Souvent activé | Généralement désactivé |
| Données persistantes | Volume ou Bind Mount | Stockage persistant adapté |
| Configuration externe | Bind Mount possible | Bind Mount RO ou mécanisme dédié |
| Objectif principal | Productivité | Stabilité et reproductibilité |

!!! success "Bonne pratique DevOps"
    En développement, les Bind Mounts
    facilitent la modification du code.

    En production, il est généralement
    préférable de construire une image
    versionnée contenant le code source
    et les dépendances nécessaires.

    Les données persistantes doivent
    rester indépendantes de cette image.


#### 6.13.4 Architecture combinant Volumes et Bind Mounts

Une application peut utiliser plusieurs
mécanismes de stockage simultanément.

Prenons l'exemple d'une application
web composée des services suivants :

- Nginx comme reverse proxy.
- Django comme application web.
- PostgreSQL comme base de données.

Les besoins de stockage ne sont pas
identiques pour chaque service.

```mermaid
flowchart TD
    A["Client HTTP / HTTPS"]

    B["Conteneur Nginx"]
    C["Conteneur Django"]
    D["Conteneur PostgreSQL"]

    E["Configuration Nginx"]
    F["Volume des fichiers médias"]
    G["Volume PostgreSQL"]

    A --> B
    B --> C
    C --> D

    B -->|Bind Mount RO| E
    C <-->|Volume RW| F
    D <-->|Volume RW| G

    classDef network fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534

    class A network
    class B,C,D container
    class E bind
    class F,G volume
```

| Service | Données | Stockage recommandé |
|---|---|---|
| Nginx | Configuration | Bind Mount RO |
| Django | Code applicatif en production | Image Docker |
| Django | Fichiers médias | Volume Docker ou stockage externe |
| PostgreSQL | Fichiers de base de données | Volume Docker |
| Application | Cache temporaire | tmpfs si adapté |

Cette architecture permet de séparer
les différents types de données selon
leurs besoins de persistance et
leurs contraintes d'accès.

!!! note "Architecture applicative"
    Les volumes Docker utilisant le driver
    local restent associés au serveur
    sur lequel ils sont stockés.

    Dans une architecture distribuée,
    un stockage partagé ou externe
    peut être nécessaire.


### 6.14 Comparaison entre Volumes et Bind Mounts

Les volumes Docker et les Bind Mounts
permettent tous les deux de conserver
les données indépendamment de la
couche d'écriture du conteneur.

Cependant, leur fonctionnement et
leur administration sont différents.

#### 6.14.1 Comparaison architecturale

```mermaid
flowchart TD
    subgraph VOL["Volume Docker"]
        A["Conteneur"]
        B["/data"]
        C["Volume vol-application"]
        D["Stockage géré par Docker"]

        A --> B
        B <--> C
        C --> D
    end

    subgraph BIND["Bind Mount"]
        E["Conteneur"]
        F["/data"]
        G["/srv/application"]
        H["Stockage géré par l'administrateur"]

        E --> F
        F <--> G
        G --> H
    end

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B,E,F container
    class C,D volume
    class G,H bind
```

#### 6.14.2 Tableau comparatif

| Caractéristique | Volume Docker | Bind Mount |
|---|---|---|
| Gestion du stockage | Docker | Administrateur |
| Source du montage | Nom du volume | Chemin du serveur hôte |
| Persistance des données | Oui | Oui |
| Montage d'un fichier individuel | Non, pour un volume classique | Oui |
| Montage d'un répertoire | Oui | Oui |
| Partage entre conteneurs | Oui | Oui |
| Lecture seule | Oui | Oui |
| Visible avec docker volume ls | Oui | Non |
| Inspection du montage | docker inspect | docker inspect |
| Dépendance à un chemin précis | Généralement faible | Forte |
| Initialisation depuis l'image | Oui, par défaut si volume vide | Non |
| Gestion par un driver de volume | Oui | Non |
| Suppression avec docker volume rm | Oui | Non |
| Adapté au code en développement | Possible | Oui |
| Adapté aux bases de données | Oui | Possible |
| Adapté aux configurations externes | Possible | Oui |

#### 6.14.3 Avantages des volumes Docker

- Gestion native par Docker.
- Séparation des données et des conteneurs.
- Identification par un nom.
- Gestion avec les commandes Docker.
- Possibilité d'utiliser différents drivers.
- Réutilisation simple entre conteneurs.
- Adaptés aux données applicatives persistantes.

#### 6.14.4 Limites des volumes Docker

- Emplacement moins directement contrôlé
  par l'administrateur avec le driver local
  dans sa configuration standard.
- Inspection directe du stockage pouvant
  nécessiter des privilèges.
- Nécessité de mettre en place une stratégie
  de sauvegarde.
- Absence de migration automatique des données
  entre différents serveurs Docker.

#### 6.14.5 Avantages des Bind Mounts

- Contrôle direct du chemin de stockage.
- Accès aux fichiers depuis le serveur hôte.
- Montage possible d'un fichier individuel.
- Intégration avec les outils d'administration.
- Adaptés aux environnements de développement.
- Possibilité d'utiliser des systèmes de fichiers
  et des points de montage existants.

#### 6.14.6 Limites des Bind Mounts

- Dépendance à l'organisation du serveur hôte.
- Risque d'exposition de fichiers sensibles.
- Risque de modification des données de l'hôte.
- Gestion des permissions parfois complexe.
- Risque de masquage des fichiers de l'image.
- Nécessité de préparer les chemins sources
  lors d'une migration vers un autre serveur.


#### 6.14.7 Choisir le mécanisme de stockage adapté

```mermaid
flowchart TD
    A["Besoin de stockage Docker"]
    B{"Données temporaires et volatiles ?"}
    C["Montage tmpfs"]
    D{"Besoin d'accéder à un chemin précis de l'hôte ?"}
    E["Bind Mount"]
    F["Volume Docker"]
    G{"L'application doit-elle modifier les données ?"}
    H["Montage en lecture seule"]
    I["Montage en lecture et écriture"]

    A --> B

    B -->|Oui| C
    B -->|Non| D

    D -->|Oui| E
    D -->|Non| F

    E --> G
    F --> G

    G -->|Non| H
    G -->|Oui| I

    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef tmpfs fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class B,D,G decision
    class F,H,I volume
    class A,E bind
    class C tmpfs
```

Ce schéma constitue une aide à la
décision pour les architectures
Docker classiques.

Le choix final doit également prendre
en compte les performances, la sécurité,
la disponibilité et les contraintes
de sauvegarde.


#### 6.14.8 Exemples de choix en production

| Besoin | Solution généralement adaptée |
|---|---|
| Données MySQL | Volume Docker |
| Données PostgreSQL | Volume Docker |
| Données Grafana | Volume Docker |
| Configuration Nginx | Bind Mount RO |
| Configuration Prometheus | Bind Mount RO |
| Certificats TLS | Bind Mount RO ou mécanisme de secrets |
| Code Django en développement | Bind Mount |
| Code Django en production | Image Docker |
| Données temporaires | tmpfs |
| Données sur un stockage NFS existant | Bind Mount ou driver de volume adapté |
| Fichiers médias utilisateurs | Volume Docker ou stockage externe |

!!! success "À retenir"
    Les volumes Docker et les Bind Mounts
    ne sont pas des mécanismes concurrents.

    Ils répondent à des besoins différents
    et peuvent être utilisés ensemble
    dans une même architecture.


### 6.15 Sécurité et bonnes pratiques

Les Bind Mounts permettent aux conteneurs
d'accéder directement à certaines parties
du système de fichiers du serveur hôte.

Cette fonctionnalité nécessite une
attention particulière en matière
de sécurité.

#### 6.15.1 Appliquer le principe du moindre privilège

Un conteneur doit uniquement accéder
aux fichiers nécessaires à son fonctionnement.

Il faut éviter de monter un répertoire
plus large que nécessaire.

Par exemple, pour une application
nécessitant uniquement sa configuration,
il est préférable de monter un répertoire
dédié plutôt qu'un répertoire système
complet.

| Chemin | Recommandation |
|---|---|
| /srv/application/config | Adapté si nécessaire |
| /srv/application/data | Adapté si nécessaire |
| /etc | À éviter |
| /root | À éviter |
| / | À proscrire dans un déploiement classique |
| /var/run/docker.sock | Accès hautement privilégié |

!!! danger "Accès au système hôte"
    Un montage trop permissif peut
    exposer des fichiers sensibles
    ou permettre la modification
    du système hôte.

    Le socket Docker donne accès à
    l'API du moteur Docker.

    Son exposition à un conteneur
    peut permettre une prise de
    contrôle du serveur dans une
    installation Docker classique.


#### 6.15.2 Privilégier les montages en lecture seule

Lorsque l'application n'a pas besoin
de modifier ses fichiers, il est
recommandé d'utiliser un montage
en lecture seule.

Exemple :

```bash
--mount type=bind,source=/srv/application/config,target=/app/config,readonly
```

Cette configuration réduit les risques
de modification accidentelle ou
malveillante des fichiers sources
à travers ce montage.

#### 6.15.3 Utiliser des répertoires dédiés

Il est recommandé d'organiser les
données applicatives dans des
répertoires clairement identifiés.

Exemple :

```text
/srv/
├── nginx/
│   ├── conf.d/
│   ├── html/
│   └── certs/
├── django/
│   ├── config/
│   └── media/
└── prometheus/
    └── config/
```

Cette organisation facilite :

- L'administration des applications.
- La gestion des permissions.
- La sauvegarde des données.
- La documentation des déploiements.
- L'automatisation avec Ansible.
- La migration vers un autre serveur.


#### 6.15.4 Gérer les permissions Linux

Les permissions des fichiers du serveur
hôte continuent de s'appliquer aux
fichiers accessibles depuis le conteneur.

Il est donc nécessaire de prendre en
compte :

- L'UID de l'utilisateur du conteneur.
- Le GID de son groupe.
- Le propriétaire des fichiers.
- Les permissions Linux.
- Les ACL éventuelles.
- Les mécanismes de sécurité supplémentaires.

Pour identifier l'utilisateur utilisé
par défaut dans un conteneur :

```bash
docker exec django-dev id
```

Pour vérifier les propriétaires
numériques des fichiers :

```bash
ls -ln /srv/application/data
```

Pour obtenir des informations détaillées :

```bash
stat /srv/application/data
```

Pour vérifier les permissions de
chaque composant d'un chemin :

```bash
namei -l /srv/application/data
```

!!! warning "Permissions excessives"
    Il ne faut pas attribuer systématiquement
    les permissions 777 aux répertoires
    montés dans les conteneurs.

    Il faut identifier l'utilisateur
    de l'application et lui attribuer
    uniquement les droits nécessaires.

    Nous approfondirons cette problématique
    dans la section consacrée aux
    permissions et aux droits d'accès.


#### 6.15.5 Vérifier les chemins sources

Avant de déployer un conteneur,
il est recommandé de vérifier
l'existence des chemins sources.

Exemple pour un répertoire :

```bash
test -d /srv/nginx/conf.d
```

Exemple pour un fichier :

```bash
test -f /srv/nginx/conf.d/default.conf
```

Dans un script d'automatisation,
nous pouvons interrompre le déploiement
si le chemin source est invalide.

```bash
#!/usr/bin/env bash

set -euo pipefail

SOURCE="/srv/nginx/conf.d"

if [[ ! -d "$SOURCE" ]]; then
    echo "Erreur : repertoire source absent"
    exit 1
fi

if [[ ! -f "$SOURCE/default.conf" ]]; then
    echo "Erreur : configuration absente"
    exit 1
fi

echo "Verification du stockage : OK"
```

Ce contrôle permet d'éviter le démarrage
d'une application avec un répertoire
source absent ou incomplet.


#### 6.15.6 Vérifier le stockage physique

Un Bind Mount utilise le système
de fichiers contenant le chemin source.

Il est donc important de vérifier
la capacité disponible.

```bash
df -hT /srv/nginx
```

Pour vérifier les inodes disponibles :

```bash
df -i /srv/nginx
```

Pour identifier le point de montage :

```bash
findmnt -T /srv/nginx
```

Pour identifier l'espace occupé :

```bash
sudo du -sh /srv/nginx
```

Dans notre environnement de formation,
Docker dispose d'un volume logique
dédié de 40 Go monté sur :

```text
/var/lib/docker
```

Cependant, un Bind Mount situé sous
`/srv` peut utiliser le système de
fichiers racine du serveur.

```mermaid
flowchart TD
    A["Serveur Docker"]

    B["Disque système"]
    C["Volume logique Docker - 40 Go"]

    D["/srv"]
    E["/var/lib/docker"]

    F["Bind Mounts"]
    G["Volumes Docker locaux"]

    A --> B
    A --> C

    B --> D
    C --> E

    D --> F
    E --> G

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef system fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef docker fill:#dcfce7,stroke:#16a34a,color:#166534

    class A host
    class B,D,F system
    class C,E,G docker
```

Ce schéma suppose que `/srv` appartient
au système de fichiers racine.

!!! warning "Saturation du disque système"
    Un serveur peut disposer de beaucoup
    d'espace libre dans `/var/lib/docker`
    tout en ayant son système de fichiers
    racine presque saturé.

    Il est nécessaire de surveiller
    chaque système de fichiers utilisé
    par les applications.


#### 6.15.7 Mettre en place une stratégie de sauvegarde

La persistance des données ne constitue
pas une sauvegarde.

Un Bind Mount protège les données
contre leur disparition lors de la
suppression classique du conteneur.

Il ne protège pas contre :

- Une suppression accidentelle.
- Une corruption des fichiers.
- Une panne du disque.
- Une erreur applicative.
- Une attaque informatique.
- Une perte complète du serveur.

Les répertoires sources doivent donc
être intégrés à la politique de
sauvegarde de l'infrastructure.

```mermaid
flowchart TD
    A["Conteneur applicatif"]
    B["Bind Mount"]
    C["Données persistantes"]
    D["Processus de sauvegarde"]
    E["Stockage de sauvegarde indépendant"]
    F["Test de restauration"]

    A <--> B
    B <--> C

    C --> D
    D --> E
    E --> F

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef backup fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A container
    class B,C storage
    class D,E,F backup
```

Pour les bases de données, il faut
utiliser une méthode de sauvegarde
garantissant la cohérence des données.

Une simple copie des fichiers d'une
base en cours d'exécution n'est pas
nécessairement suffisante.

Nous étudierons les mécanismes de
sauvegarde et de restauration dans
une section dédiée.


#### 6.15.8 Éviter les modifications manuelles non contrôlées

Dans un environnement professionnel,
les fichiers de configuration doivent
être administrés de manière rigoureuse.

Il est recommandé de :

- Versionner les configurations non sensibles
  avec Git.
- Documenter les modifications.
- Valider les configurations avant déploiement.
- Automatiser les déploiements.
- Prévoir une procédure de retour arrière.
- Ne pas stocker les mots de passe et les
  clés privées directement dans Git.

Exemple de chaîne de déploiement :

```mermaid
flowchart TD
    A["Modification de la configuration"]
    B["Dépôt Git"]
    C["Validation et revue"]
    D["Pipeline CI/CD ou Ansible"]
    E["Répertoire de configuration sur le serveur"]
    F["Bind Mount RO"]
    G["Conteneur applicatif"]
    H["Validation et rechargement"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H

    classDef git fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef automation fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A,B,C git
    class D,H automation
    class E,F storage
    class G container
```

Cette approche permet de réduire
les écarts de configuration entre
les différents environnements.


#### 6.15.9 Méthodologie de diagnostic

Lorsqu'une application rencontre
un problème avec un Bind Mount,
il faut procéder méthodiquement.

```mermaid
flowchart TD
    A["Problème d'accès aux données"]
    B{"Le conteneur fonctionne ?"}
    C["Consulter les logs et l'état du conteneur"]
    D{"Le montage est présent ?"}
    E["Vérifier la configuration Docker"]
    F{"Le chemin source est correct ?"}
    G["Corriger le chemin source"]
    H{"Les permissions sont adaptées ?"}
    I["Vérifier UID, GID et permissions"]
    J{"Le stockage dispose d'espace libre ?"}
    K["Analyser la saturation du stockage"]
    L["Vérifier le mode RO ou RW"]
    M["Analyser la configuration applicative"]

    A --> B

    B -->|Non| C
    B -->|Oui| D

    D -->|Non| E
    D -->|Oui| F

    F -->|Non| G
    F -->|Oui| H

    H -->|Non| I
    H -->|Oui| J

    J -->|Non| K
    J -->|Oui| L

    L --> M

    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef diagnostic fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef correction fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef application fill:#dcfce7,stroke:#16a34a,color:#166534

    class B,D,F,H,J decision
    class A,C,L diagnostic
    class E,G,I,K correction
    class M application
```

#### Tableau de diagnostic

| Symptôme | Cause possible | Vérification |
|---|---|---|
| Permission denied | Permissions Linux incorrectes | id, ls -ln, namei -l |
| Read-only file system | Montage en lecture seule | docker inspect |
| No such file or directory | Fichier absent ou chemin incorrect | ls, stat |
| Bind source path does not exist | Source inexistante | test -e |
| Not a directory | Incompatibilité fichier/répertoire | stat |
| No space left on device | Disque ou inodes saturés | df -hT, df -i |
| Fichiers applicatifs absents | Masquage par le montage | docker inspect, ls |
| Configuration non prise en compte | Rechargement nécessaire | docker logs |
| Ancienne version d'un fichier visible | Fichier monté remplacé par un nouvel inode | stat, inspection du montage |

!!! tip "Méthodologie d'administration système"
    Il faut distinguer les problèmes
    liés à Docker, au système de fichiers,
    aux permissions Linux et à l'application.

    Une modification des permissions
    ne résout pas nécessairement un
    problème de montage.


### 6.16 Commandes à retenir

#### Commandes Docker

| Commande | Description |
|---|---|
| `docker run -v /source:/data` | Monter un répertoire du serveur hôte. |
| `docker run -v /source:/data:ro` | Monter un répertoire en lecture seule. |
| `docker run --mount type=bind,source=/source,target=/data` | Déclarer explicitement un Bind Mount. |
| `docker inspect CONTENEUR` | Inspecter la configuration du conteneur. |
| `docker exec CONTENEUR ls -lah /data` | Vérifier les fichiers montés. |
| `docker exec CONTENEUR id` | Identifier l'utilisateur exécutant la commande. |
| `docker diff CONTENEUR` | Observer les modifications de la couche d'écriture. |
| `docker logs CONTENEUR` | Consulter les journaux du conteneur. |
| `docker stop CONTENEUR` | Arrêter un conteneur. |
| `docker rm CONTENEUR` | Supprimer un conteneur. |

#### Commandes Linux

| Commande | Description |
|---|---|
| `mkdir -p` | Créer une arborescence de répertoires. |
| `ls -lah` | Afficher les fichiers et leurs attributs. |
| `ls -ln` | Afficher les UID et GID numériques. |
| `stat` | Afficher les informations détaillées d'un fichier. |
| `namei -l` | Vérifier les permissions des composants d'un chemin. |
| `chown` | Modifier le propriétaire et le groupe. |
| `chmod` | Modifier les permissions. |
| `id` | Afficher les identifiants de l'utilisateur. |
| `df -hT` | Vérifier l'espace disque et le système de fichiers. |
| `df -i` | Vérifier les inodes disponibles. |
| `du -sh` | Mesurer l'espace occupé par un répertoire. |
| `findmnt -T` | Identifier le système de fichiers associé à un chemin. |
| `mount` | Afficher les montages Linux. |
| `test -f` | Vérifier l'existence d'un fichier ordinaire. |
| `test -d` | Vérifier l'existence d'un répertoire. |

#### Afficher uniquement les montages d'un conteneur

```bash
docker inspect CONTENEUR \
    --format '{{json .Mounts}}' | jq .
```

#### Afficher uniquement les Bind Mounts

```bash
docker inspect CONTENEUR \
    --format '{{json .Mounts}}' |
    jq '.[] | select(.Type == "bind")'
```

#### Afficher les chemins sources et destinations

```bash
docker inspect CONTENEUR \
    --format '{{json .Mounts}}' |
    jq '.[] | {
        Type,
        Source,
        Destination,
        RW
    }'
```

Cette dernière commande permet d'obtenir
rapidement les informations essentielles
lors d'un diagnostic.


### 6.17 Conclusion

Dans cette section, nous avons étudié
le fonctionnement des Bind Mounts Docker.

Nous avons notamment abordé :

- Le principe de fonctionnement des Bind Mounts.
- L'architecture des montages entre l'hôte
  et les conteneurs.
- La préparation des répertoires sources.
- L'utilisation des options `-v` et `--mount`.
- L'inspection des montages.
- Le partage des fichiers entre l'hôte
  et les conteneurs.
- La persistance des données.
- Les montages en lecture seule.
- Le montage de fichiers individuels.
- Le comportement des chemins inexistants.
- Le masquage des fichiers de l'image.
- Les cas d'utilisation avec Nginx et Django.
- Les différences entre Volumes et Bind Mounts.
- La sécurité et les bonnes pratiques.

#### Synthèse architecturale

```mermaid
flowchart TD
    subgraph HOST["Serveur hôte"]
        A["Code source"]
        B["Configuration"]
        C["Contenu web"]
        D["Données applicatives"]
    end

    subgraph DOCKER["Environnement Docker"]
        E["Conteneur Django - Développement"]
        F["Conteneur Nginx"]
        G["Conteneur applicatif"]
    end

    A <-->|Bind Mount RW| E
    B -->|Bind Mount RO| F
    C -->|Bind Mount RO| F
    D <-->|Bind Mount RW| G

    classDef source fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A,B,C,D source
    class E,F,G container
```

#### Points essentiels à retenir

| Notion | Principe |
|---|---|
| Bind Mount | Montage direct d'un chemin du serveur hôte. |
| Persistance | Indépendante du cycle de vie du conteneur. |
| Lecture seule | Protection contre les écritures à travers le montage. |
| Permissions | Dépendent notamment des UID, GID et droits Linux. |
| Masquage | Les fichiers existants à la destination deviennent inaccessibles par ce chemin. |
| Portabilité | Dépend de la disponibilité des chemins sources. |
| Sauvegarde | Doit être organisée indépendamment du montage. |
| Sécurité | Limiter les chemins exposés et les droits accordés. |

!!! success "À retenir"
    Les Bind Mounts constituent un mécanisme
    particulièrement utile pour intégrer
    les conteneurs Docker au système de
    fichiers du serveur hôte.

    Ils sont adaptés à la gestion des
    configurations externes, au développement
    applicatif et à certains besoins de
    stockage spécifiques.

    Leur utilisation doit cependant être
    accompagnée d'une gestion rigoureuse
    des permissions, de la sécurité,
    de l'espace disque et des sauvegardes.

Dans la prochaine section, nous étudierons
les montages tmpfs, qui permettent de
stocker temporairement des données
principalement en mémoire vive.




## 7. Gestion des montages tmpfs Docker

Dans les sections précédentes, nous avons étudié
deux mécanismes de stockage permettant de
conserver les données indépendamment du cycle
de vie des conteneurs :

- Les volumes Docker.
- Les Bind Mounts.

Cependant, certaines applications utilisent
des données qui ne nécessitent pas de
stockage persistant.

Docker propose un troisième mécanisme
appelé **tmpfs**.

Ce mécanisme permet de stocker temporairement
des données principalement dans la mémoire
vive du serveur hôte.


### 7.1 Comprendre les montages tmpfs

Le terme tmpfs signifie Temporary File System.

Il s'agit d'un système de fichiers Linux
temporaire utilisant la mémoire virtuelle
du système.

Les données sont principalement stockées
en mémoire vive (RAM), mais peuvent
également être transférées vers le swap
si celui-ci est disponible.

Contrairement aux volumes Docker et aux
Bind Mounts, les données d'un montage
tmpfs ne sont pas destinées à être
conservées après l'arrêt du conteneur.

#### 7.1.1 Principe de fonctionnement

Lorsqu'un conteneur utilise un montage tmpfs,
Docker demande au noyau Linux de créer
un système de fichiers temporaire.

Ce système de fichiers est accessible
depuis un répertoire du conteneur.

Par exemple :

```text
/cache
```

Les fichiers créés dans ce répertoire
sont stockés dans le système de fichiers
tmpfs et non dans la couche d'écriture
du conteneur.

#### 7.1.2 Caractéristiques principales

| Caractéristique | Description |
|---|---|
| Type de stockage | Temporaire |
| Support principal | Mémoire vive |
| Utilisation du swap | Possible |
| Persistance après arrêt | Non |
| Taille maximale | Configurable |
| Gestion des permissions | Oui |
| Partage natif entre conteneurs | Non |
| Disponibilité | Conteneurs Linux |
| Gestion par Docker | Oui |

#### 7.1.3 Cas d'utilisation

Les montages tmpfs sont notamment adaptés
aux données suivantes :

- Fichiers temporaires.
- Cache applicatif non persistant.
- Fichiers de travail intermédiaires.
- Données générées pendant un traitement.
- Fichiers PID.
- Certains fichiers de session temporaires.
- Données sensibles à durée de vie limitée.

!!! warning "Absence de persistance"
    Un montage tmpfs ne doit pas être utilisé
    pour stocker des données importantes
    devant être conservées après l'arrêt
    ou le redémarrage du conteneur.

    Il ne constitue pas une solution de
    stockage persistant.


### 7.2 Architecture du stockage tmpfs

#### 7.2.1 Architecture générale

```mermaid
flowchart TD
    subgraph HOST["Serveur hôte - Linux"]
        A["Noyau Linux"]
        B["Mémoire vive - RAM"]
        C["Swap éventuel"]

        A --> B
        B -.->|Pagination possible| C
    end

    subgraph CT["Conteneur Docker"]
        D["Application"]
        E["/cache"]
        F["Fichiers temporaires"]

        D --> E
        E --> F
    end

    E <-->|Montage tmpfs| A

    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A host
    class B,C memory
    class D,E container
    class F data
```

Le répertoire `/cache` du conteneur
correspond à un système de fichiers
temporaire géré par le noyau Linux.

Les données ne sont pas enregistrées
dans un volume Docker classique.

#### 7.2.2 Comparaison architecturale des stockages

```mermaid
flowchart TD
    A["Conteneur Docker"]

    B["Couche d'écriture"]
    C["Volume Docker"]
    D["Bind Mount"]
    E["Montage tmpfs"]

    F["Stockage du conteneur"]
    G["/var/lib/docker/volumes"]
    H["Répertoire du serveur hôte"]
    I["Mémoire virtuelle Linux"]

    J["Disque"]
    K["RAM"]
    L["Swap éventuel"]

    A --> B
    A --> C
    A --> D
    A --> E

    B --> F
    C --> G
    D --> H
    E --> I

    F --> J
    G --> J
    H --> J

    I --> K
    I -.-> L

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef disk fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B,F container
    class C,G,J disk
    class D,H bind
    class E,I,K,L memory
```

Dans cette architecture simplifiée,
les volumes et les Bind Mounts utilisent
un stockage sur disque.

Un Bind Mount peut cependant utiliser
un autre type de système de fichiers,
selon son chemin source.

Le montage tmpfs utilise la mémoire
virtuelle du système Linux.

#### 7.2.3 Environnement de démonstration

| Élément | Valeur |
|---|---|
| Serveur | zone-B24 |
| Système | Debian 13 |
| Image Docker | alpine:latest |
| Mémoire vive | Environ 3,8 Gio |
| Swap | Environ 479 Mio |
| Point de montage | /cache |
| Taille maximale du tmpfs | 64 Mio |

Les valeurs de mémoire correspondent
à notre environnement de formation.

Nous utiliserons une taille maximale
de 64 Mio pour limiter les ressources
utilisées par le montage.

!!! note "Environnement pédagogique"
    Les commandes suivantes constituent
    des exemples reproductibles.

    Les résultats affichés sont des
    résultats attendus et peuvent varier
    selon la version de Docker et du
    noyau Linux.


### 7.3 Créer un montage avec l'option --tmpfs

Docker permet de créer directement
un montage tmpfs avec l'option `--tmpfs`.

#### 7.3.1 Syntaxe générale

```text
--tmpfs POINT_DE_MONTAGE:OPTIONS
```

Exemple :

```bash
--tmpfs /cache:rw,size=64m
```

| Paramètre | Description |
|---|---|
| /cache | Point de montage dans le conteneur. |
| rw | Lecture et écriture. |
| size=64m | Taille maximale de 64 Mio. |

#### 7.3.2 Créer un conteneur

```bash
docker run -dit \
    --name stockage-tmpfs1 \
    --tmpfs /cache:rw,size=64m \
    alpine:latest sh
```

Dans cet exemple, Docker crée un système
de fichiers tmpfs accessible depuis
le répertoire `/cache`.

#### 7.3.3 Vérifier le conteneur

```bash
docker ps
```

Exemple de résultat simplifié :

```text
IMAGE           COMMAND   STATUS   NAMES
alpine:latest   "sh"      Up       stockage-tmpfs1
```

#### 7.3.4 Vérifier le point de montage

```bash
docker exec stockage-tmpfs1 ls -ld /cache
```

Vérifions également son contenu :

```bash
docker exec stockage-tmpfs1 ls -lah /cache
```

Le répertoire est initialement vide.

#### 7.3.5 Créer un fichier temporaire

```bash
docker exec stockage-tmpfs1 sh -c \
    'echo "Donnees temporaires Docker" > /cache/formation.txt'
```

Affichons le contenu du fichier :

```bash
docker exec stockage-tmpfs1 \
    cat /cache/formation.txt
```

Résultat attendu :

```text
Donnees temporaires Docker
```

#### 7.3.6 Créer un deuxième fichier

```bash
docker exec stockage-tmpfs1 sh -c \
    'echo "Cache applicatif" > /cache/cache.txt'
```

Vérifions les fichiers :

```bash
docker exec stockage-tmpfs1 ls -lh /cache
```

Exemple de résultat :

```text
formation.txt
cache.txt
```

Ces fichiers sont enregistrés dans
le système de fichiers tmpfs.

#### 7.3.7 Architecture des données temporaires

```mermaid
flowchart TD
    A["Conteneur stockage-tmpfs1"]
    B["Application"]
    C["/cache"]

    D["Système de fichiers tmpfs"]
    E["formation.txt"]
    F["cache.txt"]

    G["Mémoire virtuelle Linux"]

    A --> B
    B --> C

    C <-->|Lecture / Écriture| D

    D --> E
    D --> F

    D --> G

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C container
    class D,G memory
    class E,F data
```

!!! info "Stockage indépendant"
    Les fichiers créés dans `/cache`
    ne sont pas enregistrés dans la
    couche d'écriture du conteneur.


### 7.4 Inspecter et vérifier le montage tmpfs

Il est important de savoir identifier
un montage tmpfs à la fois depuis
Docker et depuis le système Linux.

#### 7.4.1 Inspecter la configuration Docker

Pour un montage créé avec l'option
`--tmpfs`, nous pouvons consulter
le champ `HostConfig.Tmpfs`.

```bash
docker inspect stockage-tmpfs1 \
    --format '{{json .HostConfig.Tmpfs}}' | jq .
```

Exemple de résultat :

```json
{
    "/cache": "rw,size=64m"
}
```

Cette configuration indique que :

- Le point de montage est `/cache`.
- Le montage autorise la lecture et l'écriture.
- Sa taille maximale est de 64 Mio.

#### 7.4.2 Consulter les montages du conteneur

```bash
docker inspect stockage-tmpfs1 \
    --format '{{json .Mounts}}' | jq .
```

Selon la syntaxe utilisée et la version
de Docker, les informations relatives
au tmpfs peuvent être présentées
différemment.

Il est donc recommandé de consulter
également les champs suivants :

```bash
docker inspect stockage-tmpfs1 \
    --format '{{json .HostConfig.Tmpfs}}' | jq .
```

```bash
docker inspect stockage-tmpfs1 \
    --format '{{json .HostConfig.Mounts}}' | jq .
```

#### 7.4.3 Vérifier le montage depuis Linux

```bash
docker exec stockage-tmpfs1 \
    sh -c "mount | grep ' /cache '"
```

Exemple de résultat :

```text
tmpfs on /cache type tmpfs (rw,relatime,size=65536k)
```

Les options supplémentaires peuvent
varier selon l'environnement.

| Élément | Description |
|---|---|
| tmpfs | Système de fichiers temporaire. |
| /cache | Point de montage. |
| rw | Lecture et écriture. |
| relatime | Gestion des dates d'accès. |
| size=65536k | Taille maximale de 64 Mio. |

#### 7.4.4 Consulter les informations du noyau

Nous pouvons également consulter
les montages directement depuis
le système de fichiers `/proc`.

```bash
docker exec stockage-tmpfs1 \
    sh -c "grep ' /cache ' /proc/mounts"
```

Ou utiliser les informations détaillées
de l'espace de montage du processus :

```bash
docker exec stockage-tmpfs1 \
    sh -c "grep ' /cache ' /proc/self/mountinfo"
```

Ces commandes permettent de confirmer
que `/cache` correspond à un véritable
montage tmpfs au niveau du noyau Linux.

#### 7.4.5 Vérifier la capacité du montage

```bash
docker exec stockage-tmpfs1 df -h /cache
```

Exemple de résultat :

```text
Filesystem   Size    Used   Available   Use%   Mounted on
tmpfs        64.0M   8.0K   64.0M       0%     /cache
```

| Colonne | Description |
|---|---|
| Filesystem | Type de système de fichiers. |
| Size | Capacité maximale du montage. |
| Used | Espace actuellement utilisé. |
| Available | Espace encore disponible dans le montage. |
| Use% | Pourcentage d'utilisation. |
| Mounted on | Point de montage. |

!!! note "Capacité disponible"
    L'espace disponible indiqué par `df`
    correspond à la limite du système
    de fichiers tmpfs.

    Il ne garantit pas que le serveur
    dispose réellement de suffisamment
    de mémoire pour utiliser toute
    cette capacité.

#### 7.4.6 Vérifier les volumes Docker

```bash
docker volume ls
```

Le montage tmpfs ne crée pas de
nouvel objet volume Docker.

Il n'apparaît donc pas dans la liste
des volumes.

#### 7.4.7 Observer les modifications avec docker diff

```bash
docker diff stockage-tmpfs1
```

La commande `docker diff` permet
d'observer les modifications de
la couche d'écriture du conteneur.

Les fichiers créés dans le système
de fichiers tmpfs ne font pas partie
de cette couche.

Le point de montage lui-même peut
apparaître dans le résultat.

#### 7.4.8 Synthèse des commandes de vérification

| Commande | Utilité |
|---|---|
| docker inspect | Vérifier la configuration Docker. |
| mount | Identifier le montage Linux. |
| df -h | Vérifier la capacité du tmpfs. |
| cat /proc/mounts | Consulter les montages du processus. |
| docker volume ls | Vérifier les objets volumes Docker. |
| docker diff | Observer la couche d'écriture. |

!!! tip "Méthodologie de diagnostic"
    Il faut distinguer la configuration
    déclarée dans Docker du montage
    réellement visible par le processus
    à l'intérieur du conteneur.


### 7.5 Créer un montage avec --mount type=tmpfs

Docker propose également l'option
`--mount` pour déclarer un montage
tmpfs de manière explicite.

#### 7.5.1 Syntaxe générale

```text
--mount type=tmpfs,target=POINT_DE_MONTAGE,OPTIONS
```

Exemple :

```bash
--mount type=tmpfs,target=/cache,tmpfs-size=67108864
```

| Paramètre | Description |
|---|---|
| type=tmpfs | Type de montage. |
| target | Point de montage dans le conteneur. |
| tmpfs-size | Taille maximale en octets. |
| tmpfs-mode | Permissions initiales du montage. |

#### 7.5.2 Comprendre la conversion de taille

La taille de 64 Mio correspond à :

```text
64 × 1024 × 1024 = 67108864 octets
```

| Taille | Valeur en octets |
|---|---:|
| 16 Mio | 16777216 |
| 32 Mio | 33554432 |
| 64 Mio | 67108864 |
| 128 Mio | 134217728 |
| 256 Mio | 268435456 |
| 512 Mio | 536870912 |
| 1 Gio | 1073741824 |

#### 7.5.3 Créer un deuxième conteneur

```bash
docker run -dit \
    --name stockage-tmpfs2 \
    --mount type=tmpfs,target=/cache,tmpfs-size=67108864 \
    alpine:latest sh
```

#### 7.5.4 Vérifier le montage

```bash
docker exec stockage-tmpfs2 df -h /cache
```

Exemple de résultat :

```text
Filesystem   Size    Used   Available   Use%   Mounted on
tmpfs        64.0M   0      64.0M       0%     /cache
```

#### 7.5.5 Inspecter la configuration

```bash
docker inspect stockage-tmpfs2 \
    --format '{{json .HostConfig.Mounts}}' | jq .
```

Exemple de résultat simplifié :

```json
[
    {
        "Type": "tmpfs",
        "Target": "/cache",
        "TmpfsOptions": {
            "SizeBytes": 67108864
        }
    }
]
```

Le champ `SizeBytes` correspond à
la taille maximale du système de
fichiers tmpfs.

#### 7.5.6 Vérifier l'isolation des données

Le conteneur `stockage-tmpfs1` contient
les fichiers créés précédemment.

```bash
docker exec stockage-tmpfs1 ls /cache
```

Résultat attendu :

```text
cache.txt
formation.txt
```

Vérifions le deuxième conteneur :

```bash
docker exec stockage-tmpfs2 ls -lah /cache
```

Le répertoire est initialement vide.

Essayons de consulter le fichier
du premier conteneur :

```bash
docker exec stockage-tmpfs2 \
    cat /cache/formation.txt
```

Résultat attendu :

```text
cat: can't open '/cache/formation.txt': No such file or directory
```

Chaque montage tmpfs est indépendant.

Le fait d'utiliser le même chemin
`/cache` dans plusieurs conteneurs
ne signifie pas que les données
sont partagées.

#### 7.5.7 Architecture de plusieurs montages tmpfs

```mermaid
flowchart TD
    subgraph CT1["Conteneur stockage-tmpfs1"]
        A["Application 1"]
        B["/cache"]
        C["tmpfs 1 - 64 Mio"]
        D["formation.txt"]
        E["cache.txt"]

        A --> B
        B --> C
        C --> D
        C --> E
    end

    subgraph CT2["Conteneur stockage-tmpfs2"]
        F["Application 2"]
        G["/cache"]
        H["tmpfs 2 - 64 Mio"]
        I["Répertoire indépendant"]

        F --> G
        G --> H
        H --> I
    end

    J["Mémoire virtuelle du serveur hôte"]

    C --> J
    H --> J

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef data fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,F,G container
    class C,H,J memory
    class D,E,I data
```

Les deux montages utilisent les ressources
mémoire du même serveur, mais leurs
systèmes de fichiers sont indépendants.

#### 7.5.8 Comparaison des syntaxes

| Caractéristique | --tmpfs | --mount type=tmpfs |
|---|---|---|
| Syntaxe | Courte | Explicite |
| Point de montage | /cache | target=/cache |
| Taille maximale | size=64m | tmpfs-size=67108864 |
| Permissions | mode=0700 | tmpfs-mode=0700 |
| Options Linux supplémentaires | Plus flexible | Options dédiées |
| Partage des données | Non | Non |
| Persistance | Non | Non |

!!! success "À retenir"
    Les options `--tmpfs` et
    `--mount type=tmpfs` permettent
    toutes les deux de créer un
    système de fichiers temporaire.

    L'option `--tmpfs` permet également
    de déclarer différentes options
    de montage Linux.


### 7.6 Limiter la taille du stockage tmpfs

La mémoire vive est une ressource
partagée entre le système d'exploitation,
les conteneurs et les autres services.

Il est donc important de limiter
la taille maximale des montages tmpfs.

#### 7.6.1 Comprendre la limite de taille

Dans les exemples précédents,
nous avons défini une taille
maximale de 64 Mio.

Cette limite ne signifie pas que
Docker réserve immédiatement
64 Mio de mémoire physique.

La mémoire est utilisée progressivement,
en fonction des données réellement
enregistrées dans le montage.

```mermaid
flowchart TD
    A["Montage tmpfs - Limite 64 Mio"]

    B["Création du montage"]
    C["Écriture de 10 Mio"]
    D["Écriture de 20 Mio supplémentaires"]
    E["Limite maximale atteinte"]

    F["Faible consommation initiale"]
    G["Environ 10 Mio de données"]
    H["Environ 30 Mio de données"]
    I["Nouvelles écritures refusées"]

    A --> B
    B --> C
    C --> D
    D --> E

    B --> F
    C --> G
    D --> H
    E --> I

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,B,C,D process
    class F,G,H memory
    class E,I error
```

La consommation réelle comprend
également les métadonnées et les
autres ressources nécessaires
au système de fichiers.

#### 7.6.2 Vérifier la capacité initiale

```bash
docker exec stockage-tmpfs2 df -h /cache
```

Exemple de résultat :

```text
Filesystem   Size    Used   Available   Use%   Mounted on
tmpfs        64.0M   0      64.0M       0%     /cache
```

#### 7.6.3 Créer un fichier de 10 Mio

La commande `dd` permet de créer
un fichier de taille déterminée.

```bash
docker exec stockage-tmpfs2 \
    dd if=/dev/zero of=/cache/test-10m.bin bs=1M count=10
```

| Paramètre | Description |
|---|---|
| if=/dev/zero | Source produisant des octets nuls. |
| of=/cache/test-10m.bin | Fichier de destination. |
| bs=1M | Taille d'un bloc de 1 Mio. |
| count=10 | Nombre de blocs à écrire. |

La taille du fichier est donc de :

```text
1 Mio × 10 = 10 Mio
```

Vérifions le fichier :

```bash
docker exec stockage-tmpfs2 ls -lh /cache
```

Exemple de résultat :

```text
-rw-r--r-- 1 root root 10.0M test-10m.bin
```

#### 7.6.4 Observer l'utilisation du montage

```bash
docker exec stockage-tmpfs2 df -h /cache
```

Exemple de résultat :

```text
Filesystem   Size    Used   Available   Use%   Mounted on
tmpfs        64.0M   10.0M  54.0M       16%    /cache
```

Le montage dispose encore d'environ
54 Mio d'espace disponible.

#### 7.6.5 Créer un fichier supplémentaire

```bash
docker exec stockage-tmpfs2 \
    dd if=/dev/zero of=/cache/test-20m.bin bs=1M count=20
```

Vérifions l'utilisation :

```bash
docker exec stockage-tmpfs2 df -h /cache
```

Exemple de résultat :

```text
Filesystem   Size    Used   Available   Use%   Mounted on
tmpfs        64.0M   30.0M  34.0M       47%    /cache
```

#### 7.6.6 Dépasser la capacité maximale

Essayons maintenant de créer un
fichier supplémentaire de 40 Mio.

Cette démonstration doit être réalisée
uniquement dans un environnement
de formation disposant de suffisamment
de mémoire.

```bash
docker exec stockage-tmpfs2 \
    dd if=/dev/zero of=/cache/test-40m.bin bs=1M count=40
```

La capacité restante étant d'environ
34 Mio, l'écriture ne peut pas être
effectuée intégralement.

Message d'erreur attendu :

```text
No space left on device
```

Un fichier partiellement écrit peut
rester présent dans le répertoire.

#### 7.6.7 Vérifier la saturation

```bash
docker exec stockage-tmpfs2 df -h /cache
```

Exemple de résultat :

```text
Filesystem   Size    Used   Available   Use%   Mounted on
tmpfs        64.0M   64.0M  0           100%   /cache
```

Le montage a atteint sa limite maximale.

Cela ne signifie pas nécessairement
que toute la mémoire vive du serveur
est utilisée.

Seul le système de fichiers tmpfs
concerné a atteint sa capacité.

#### 7.6.8 Supprimer les fichiers de démonstration

```bash
docker exec stockage-tmpfs2 \
    rm -f /cache/test-10m.bin \
          /cache/test-20m.bin \
          /cache/test-40m.bin
```

Vérifions de nouveau l'espace disponible :

```bash
docker exec stockage-tmpfs2 df -h /cache
```

Exemple de résultat :

```text
Filesystem   Size    Used   Available   Use%   Mounted on
tmpfs        64.0M   0      64.0M       0%     /cache
```

L'espace occupé par les fichiers est
libéré lorsqu'ils sont supprimés et
qu'aucun processus ne les maintient ouverts.

#### 7.6.9 Synthèse des opérations

| Opération | Espace utilisé approximatif | Utilisation |
|---|---:|---:|
| Création du montage | 0 Mio | 0 % |
| Création du premier fichier | 10 Mio | 16 % |
| Création du deuxième fichier | 30 Mio | 47 % |
| Tentative d'écriture supplémentaire | 64 Mio | 100 % |
| Suppression des fichiers | 0 Mio | 0 % |

!!! warning "Gestion des ressources"
    Une limite tmpfs protège contre
    une croissance illimitée du
    système de fichiers concerné.

    Elle ne remplace pas une limite
    globale de mémoire du conteneur.

    Il faut également surveiller
    la consommation mémoire des
    processus applicatifs.


### 7.7 Cycle de vie des données tmpfs

La principale différence entre
un montage tmpfs et un stockage
persistant concerne le cycle
de vie des données.

Les données d'un montage tmpfs
disparaissent lorsque le conteneur
est arrêté.

#### 7.7.1 Vérifier les données avant l'arrêt

```bash
docker exec stockage-tmpfs1 ls -lah /cache
```

Fichiers attendus :

```text
formation.txt
cache.txt
```

Vérifions le contenu :

```bash
docker exec stockage-tmpfs1 \
    cat /cache/formation.txt
```

Résultat attendu :

```text
Donnees temporaires Docker
```

#### 7.7.2 Arrêter le conteneur

```bash
docker stop stockage-tmpfs1
```

Vérifions son état :

```bash
docker ps -a \
    --filter name=stockage-tmpfs1
```

Le conteneur existe toujours,
mais il est arrêté.

Le système de fichiers tmpfs
utilisé pendant son exécution
est démonté.

#### 7.7.3 Redémarrer le même conteneur

```bash
docker start stockage-tmpfs1
```

Vérifions son contenu :

```bash
docker exec stockage-tmpfs1 ls -lah /cache
```

Le système de fichiers tmpfs
est de nouveau disponible,
mais son contenu est vide.

Essayons de retrouver le fichier :

```bash
docker exec stockage-tmpfs1 \
    cat /cache/formation.txt
```

Résultat attendu :

```text
cat: can't open '/cache/formation.txt': No such file or directory
```

Le conteneur possède toujours
le même identifiant.

Cependant, le montage tmpfs
a été recréé sans les anciennes
données.

#### 7.7.4 Architecture du cycle de vie

```mermaid
flowchart TD
    A["Conteneur en cours d'exécution"]
    B["tmpfs contenant des fichiers"]

    C["docker stop"]
    D["Démontage du tmpfs"]
    E["Données temporaires perdues"]

    F["docker start"]
    G["Même conteneur"]
    H["Nouveau montage tmpfs vide"]

    A --> B
    B --> C
    C --> D
    D --> E

    E --> F
    F --> G
    G --> H

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef command fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef deleted fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,G container
    class B,H memory
    class C,F command
    class D,E deleted
```

#### 7.7.5 Comparer avec la couche d'écriture

Créons un fichier dans la couche
d'écriture du conteneur :

```bash
docker exec stockage-tmpfs1 sh -c \
    'echo "Donnees couche ecriture" > /root/persistant.txt'
```

Créons un autre fichier dans
le montage tmpfs :

```bash
docker exec stockage-tmpfs1 sh -c \
    'echo "Donnees temporaires" > /cache/temporaire.txt'
```

Nous disposons maintenant de deux
fichiers utilisant des mécanismes
de stockage différents.

| Fichier | Mécanisme de stockage |
|---|---|
| /root/persistant.txt | Couche d'écriture |
| /cache/temporaire.txt | Montage tmpfs |

Redémarrons le conteneur :

```bash
docker restart stockage-tmpfs1
```

Vérifions le premier fichier :

```bash
docker exec stockage-tmpfs1 \
    cat /root/persistant.txt
```

Résultat attendu :

```text
Donnees couche ecriture
```

Vérifions le deuxième fichier :

```bash
docker exec stockage-tmpfs1 \
    cat /cache/temporaire.txt
```

Résultat attendu :

```text
cat: can't open '/cache/temporaire.txt': No such file or directory
```

La couche d'écriture est conservée
lors du redémarrage du conteneur.

Les données du montage tmpfs
sont perdues.

#### 7.7.6 Architecture comparative

```mermaid
flowchart TD
    A["Conteneur Docker"]

    B["Couche d'écriture"]
    C["Montage tmpfs"]

    D["/root/persistant.txt"]
    E["/cache/temporaire.txt"]

    F["docker restart"]

    G["Fichier conservé"]
    H["Fichier perdu"]

    A --> B
    A --> C

    B --> D
    C --> E

    D --> F
    E --> F

    F --> G
    F --> H

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef command fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B,D container
    class C,E memory
    class F command
    class G success
    class H error
```

#### 7.7.7 Comparaison du cycle de vie des données

| Opération | Couche d'écriture | Volume Docker | Bind Mount | tmpfs |
|---|---|---|---|---|
| Conteneur en cours d'exécution | Conservée | Conservé | Conservé | Conservé |
| docker pause | Conservée | Conservé | Conservé | Conservé |
| docker unpause | Conservée | Conservé | Conservé | Conservé |
| docker stop | Conservée | Conservé | Conservé | Perdu |
| docker start après arrêt | Conservée | Conservé | Conservé | Vide |
| docker restart | Conservée | Conservé | Conservé | Vide |
| docker rm sans suppression des volumes | Supprimée | Conservé | Conservé | Perdu |
| Nouveau conteneur avec la même source persistante | Non récupérée | Récupéré | Récupéré | Vide |

#### 7.7.8 Différence entre pause et arrêt

La commande `docker pause` suspend
les processus du conteneur.

```bash
docker pause stockage-tmpfs1
```

Le conteneur n'est pas arrêté
et ses montages restent présents.

La commande suivante permet de
reprendre son exécution :

```bash
docker unpause stockage-tmpfs1
```

Les données du tmpfs restent
disponibles tant que le montage
n'a pas été démonté.

!!! success "À retenir"
    Contrairement à la couche d'écriture,
    un montage tmpfs ne conserve pas
    ses données après l'arrêt du conteneur.

    Même si nous redémarrons exactement
    le même conteneur, le système de
    fichiers tmpfs est recréé vide.

    Ce comportement est particulièrement
    adapté aux données temporaires.




### 7.8 Consommation de mémoire et swap

Les montages tmpfs utilisent les ressources
de la mémoire virtuelle du serveur hôte.

Il est donc important de comprendre leur
impact sur les performances et la stabilité
du système.


#### 7.8.1 Comprendre la mémoire virtuelle

Linux utilise plusieurs mécanismes pour
gérer les ressources mémoire :

- La mémoire vive (RAM).
- Le swap.
- Le cache du système de fichiers.
- La mémoire utilisée par les processus.
- La mémoire partagée.

Les montages tmpfs utilisent principalement
la mémoire vive, mais leurs pages mémoire
peuvent également être transférées vers
le swap.


#### 7.8.2 Architecture de la consommation mémoire

```mermaid
flowchart TD
    A["Serveur hôte Linux"]

    B["Mémoire virtuelle"]
    C["RAM"]
    D["Swap"]

    E["Système d'exploitation"]
    F["Processus applicatifs"]
    G["Montages tmpfs"]
    H["Cache système"]

    A --> B
    B --> C
    B --> D

    E --> C
    F --> C
    G --> C
    H --> C

    G -.->|Pagination possible| D

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef process fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef swap fill:#fef3c7,stroke:#d97706,color:#92400e

    class A host
    class B,C memory
    class D swap
    class E,F,G,H process
```

Les montages tmpfs partagent les ressources
mémoire avec les autres services du serveur.

Ils ne disposent pas d'une mémoire physique
réservée exclusivement à leur utilisation.


#### 7.8.3 Observer la mémoire depuis le serveur hôte

La commande suivante permet de consulter
l'utilisation de la mémoire :

```bash
free -h
```

Exemple de résultat simplifié issu de
notre environnement de formation :

```text
               total    used    available
Mem:           3.8Gi    1.2Gi   2.6Gi
Swap:          479Mi    0B      479Mi
```

| Indicateur | Description |
|---|---|
| total | Quantité totale de mémoire. |
| used | Mémoire actuellement utilisée. |
| available | Estimation de la mémoire disponible pour de nouvelles applications. |
| Swap | Espace de pagination disponible. |

Pour consulter des informations plus
détaillées :

```bash
grep -E 'MemTotal|MemAvailable|Shmem|SwapTotal|SwapFree' /proc/meminfo
```

Le champ `Shmem` inclut notamment
la mémoire utilisée par les systèmes
de fichiers tmpfs et d'autres mécanismes
de mémoire partagée.

Il ne représente pas exclusivement
les montages tmpfs Docker.


#### 7.8.4 Vérifier le swap

```bash
swapon --show
```

Cette commande permet d'identifier
les espaces de swap actifs.

```bash
free -h
```

Le swap peut être utilisé lorsque
Linux doit libérer de la mémoire vive.

!!! warning "Données sensibles"
    Les données d'un montage tmpfs peuvent
    être transférées vers le swap.

    L'utilisation de tmpfs ne garantit donc
    pas que les données ne seront jamais
    écrites sur un disque physique.

    Pour les données sensibles, il faut
    également prendre en compte la politique
    de swap et son éventuel chiffrement.


#### 7.8.5 Observer la consommation des conteneurs

Docker fournit la commande suivante :

```bash
docker stats
```

Pour obtenir un résultat sans actualisation
continue :

```bash
docker stats --no-stream
```

Pour surveiller uniquement un conteneur :

```bash
docker stats --no-stream stockage-tmpfs1
```

| Indicateur | Description |
|---|---|
| CPU % | Utilisation du processeur. |
| MEM USAGE | Consommation mémoire affichée par Docker. |
| MEM LIMIT | Limite mémoire du conteneur. |
| MEM % | Pourcentage de mémoire utilisée. |
| NET I/O | Activité réseau. |
| BLOCK I/O | Activité des périphériques de stockage. |
| PIDS | Nombre de tâches comptabilisées. |

La mémoire utilisée par les montages tmpfs
peut être comptabilisée dans les ressources
mémoire du conteneur par les cgroups Linux.

La valeur affichée par `docker stats`
ne correspond pas uniquement aux données
enregistrées dans le tmpfs.


#### 7.8.6 Limiter la mémoire du conteneur

Docker permet de définir une limite
globale de mémoire avec l'option
`--memory`.

Exemple :

```bash
docker run -dit \
    --name stockage-tmpfs-limite \
    --memory=256m \
    --tmpfs /cache:rw,size=64m \
    alpine:latest sh
```

Dans cette configuration :

| Ressource | Limite |
|---|---:|
| Mémoire du conteneur | 256 Mio |
| Capacité du tmpfs | 64 Mio |

La limite du montage tmpfs et la limite
mémoire du conteneur sont deux mécanismes
différents.

```mermaid
flowchart TD
    A["Conteneur Docker"]
    B["Limite mémoire : 256 Mio"]

    C["Processus applicatifs"]
    D["Montage tmpfs"]
    E["Autres allocations mémoire"]

    F["Limite tmpfs : 64 Mio"]

    A --> B

    B --> C
    B --> D
    B --> E

    D --> F

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef limit fill:#fef3c7,stroke:#d97706,color:#92400e

    class A container
    class C,D,E memory
    class B,F limit
```

La capacité maximale du tmpfs ne constitue
pas une réservation de mémoire.

Les processus applicatifs et les données
temporaires participent à la consommation
globale de mémoire du conteneur.


#### 7.8.7 Inspecter la limite mémoire

```bash
docker inspect stockage-tmpfs-limite \
    --format '{{.HostConfig.Memory}}'
```

Résultat attendu :

```text
268435456
```

Cette valeur est exprimée en octets.

```text
256 × 1024 × 1024 = 268435456 octets
```

Vérifions également la configuration
du montage tmpfs :

```bash
docker inspect stockage-tmpfs-limite \
    --format '{{json .HostConfig.Tmpfs}}' | jq .
```

Résultat attendu :

```json
{
    "/cache": "rw,size=64m"
}
```


#### 7.8.8 Contrôler l'utilisation du swap

Docker propose également l'option
`--memory-swap`.

Exemple :

```bash
docker run -dit \
    --name stockage-tmpfs-noswap \
    --memory=256m \
    --memory-swap=256m \
    --tmpfs /cache:rw,size=64m \
    alpine:latest sh
```

Lorsque la gestion du swap par les
cgroups est prise en charge, une valeur
de `--memory-swap` identique à celle
de `--memory` empêche le conteneur
d'utiliser du swap.

| Configuration | Comportement |
|---|---|
| --memory=256m | Limite mémoire de 256 Mio. |
| --memory-swap=512m | Limite mémoire et swap combinés de 512 Mio. |
| --memory-swap=256m | Pas de swap autorisé si la limite mémoire est de 256 Mio. |
| --memory-swap=-1 | Swap non limité par Docker, dans la limite des ressources disponibles sur l'hôte. |

!!! note "Compatibilité"
    Le comportement des limites mémoire
    dépend notamment du noyau Linux,
    de la configuration du swap et
    de la prise en charge des cgroups.


#### 7.8.9 Comprendre les erreurs mémoire

Deux situations différentes peuvent
se produire.

| Situation | Conséquence possible |
|---|---|
| Capacité maximale du tmpfs atteinte | No space left on device |
| Limite mémoire du conteneur atteinte | Échec d'allocation ou intervention de l'OOM Killer |
| Mémoire disponible insuffisante sur l'hôte | Pression mémoire et dégradation des performances |

OOM signifie Out Of Memory.

Lorsque le système ne parvient plus
à satisfaire certaines allocations
mémoire, le noyau Linux peut arrêter
un ou plusieurs processus afin de
libérer des ressources.

Pour vérifier si Docker a enregistré
un arrêt lié à un manque de mémoire :

```bash
docker inspect stockage-tmpfs-limite \
    --format '{{.State.OOMKilled}}'
```

Pour consulter les événements du noyau :

```bash
sudo journalctl -k | grep -iE 'oom|out of memory|killed process'
```


#### 7.8.10 Méthodologie de diagnostic

```mermaid
flowchart TD
    A["Problème d'écriture dans tmpfs"]

    B["Vérifier df -h /cache"]
    C{"tmpfs saturé ?"}

    D["Vérifier la taille du montage"]
    E["Vérifier docker stats"]
    F["Vérifier free -h"]
    G["Vérifier les limites mémoire"]
    H["Consulter les événements OOM"]

    A --> B
    B --> C

    C -->|Oui| D
    C -->|Non| E

    E --> F
    F --> G
    G --> H

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef diagnostic fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B process
    class C decision
    class D,E,F,G,H diagnostic
```

!!! success "À retenir"
    La capacité d'un montage tmpfs,
    la consommation mémoire du conteneur
    et la mémoire disponible sur le serveur
    sont trois indicateurs différents.

    Ils doivent être surveillés conjointement.



### 7.9 Permissions et options de montage

Comme les autres systèmes de fichiers Linux,
tmpfs prend en charge différents mécanismes
de permissions et de sécurité.


#### 7.9.1 Définir les permissions initiales

L'option `mode` permet de définir
les permissions initiales de la racine
du système de fichiers tmpfs.

Exemple :

```bash
docker run -dit \
    --name stockage-tmpfs-permissions \
    --tmpfs /cache:rw,size=64m,mode=0700 \
    alpine:latest sh
```

Vérifions les permissions :

```bash
docker exec stockage-tmpfs-permissions \
    ls -ld /cache
```

Exemple de résultat :

```text
drwx------ 2 root root 40 Dec 24 12:00 /cache
```

Les permissions `0700` signifient
que seul le propriétaire dispose
des droits de lecture, d'écriture
et de traversée du répertoire.


#### 7.9.2 Comprendre les permissions Linux

| Mode | Propriétaire | Groupe | Autres |
|---|---|---|---|
| 0700 | rwx | --- | --- |
| 0750 | rwx | r-x | --- |
| 0755 | rwx | r-x | r-x |
| 0770 | rwx | rwx | --- |
| 0777 | rwx | rwx | rwx |
| 1777 | rwx | rwx | rwx avec Sticky Bit |

Le Sticky Bit limite notamment la
suppression et le renommage des fichiers
par les autres utilisateurs dans un
répertoire partagé.

Il est couramment utilisé sur le
répertoire `/tmp`.

!!! warning "Permissions excessives"
    Il faut éviter d'attribuer des droits
    d'écriture à tous les utilisateurs
    lorsque l'application n'en a pas besoin.


#### 7.9.3 Définir le propriétaire du montage

Les options `uid` et `gid` permettent
de définir le propriétaire et le groupe
initiaux du montage tmpfs.

```bash
docker run -dit \
    --name stockage-tmpfs-user \
    --user 1000:1000 \
    --tmpfs /cache:rw,size=64m,uid=1000,gid=1000,mode=0700 \
    alpine:latest sh
```

| Paramètre | Description |
|---|---|
| --user 1000:1000 | Exécution du processus avec UID et GID 1000. |
| uid=1000 | Propriétaire initial du montage. |
| gid=1000 | Groupe initial du montage. |
| mode=0700 | Accès réservé au propriétaire. |

Vérifions l'identité du processus :

```bash
docker exec stockage-tmpfs-user id
```

Vérifions les permissions numériques :

```bash
docker exec stockage-tmpfs-user \
    ls -ldn /cache
```

Vérifions la possibilité d'écrire :

```bash
docker exec stockage-tmpfs-user \
    touch /cache/test.txt
```

Dans cette configuration, le processus
n'a pas besoin de fonctionner avec
l'utilisateur root pour écrire dans
le montage.


#### 7.9.4 Architecture des permissions

```mermaid
flowchart TD
    A["Conteneur Docker"]

    B["Application UID 1000"]
    C["Autre utilisateur UID 2000"]

    D["/cache"]
    E["UID 1000 - GID 1000"]
    F["Permissions 0700"]

    A --> B
    A --> C

    B -->|Accès autorisé| D
    C -.->|Accès refusé| D

    D --> E
    D --> F

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A container
    class B success
    class C error
    class D,E,F memory
```

Cette architecture représente le contrôle
d'accès classique d'un utilisateur non
privilégié.


#### 7.9.5 L'option noexec

L'option `noexec` interdit l'exécution
directe de programmes depuis le système
de fichiers concerné.

Exemple :

```bash
docker run -dit \
    --name stockage-tmpfs-noexec \
    --tmpfs /cache:rw,size=64m,noexec \
    alpine:latest sh
```

Créons un script de démonstration :

```bash
docker exec stockage-tmpfs-noexec sh -c \
    'printf "#!/bin/sh\necho Formation Docker\n" > /cache/test.sh'
```

Attribuons les permissions d'exécution :

```bash
docker exec stockage-tmpfs-noexec \
    chmod +x /cache/test.sh
```

Essayons d'exécuter directement le script :

```bash
docker exec stockage-tmpfs-noexec \
    sh -c '/cache/test.sh'
```

Résultat attendu :

```text
Permission denied
```

!!! warning "Limite de noexec"
    L'option noexec interdit l'exécution
    directe depuis le système de fichiers.

    Elle n'empêche pas nécessairement
    un interpréteur de lire et d'exécuter
    le contenu d'un script.

    Par exemple :

    ```bash
    sh /cache/test.sh
    ```

    Elle ne constitue donc pas une
    protection complète contre
    l'exécution de code malveillant.


#### 7.9.6 L'option nosuid

L'option `nosuid` empêche notamment
la prise en compte des bits SetUID
et SetGID lors de l'exécution de
programmes depuis le montage.

Elle empêche également la prise en
compte des capacités de fichiers
Linux sur ce montage.

Exemple :

```bash
--tmpfs /cache:rw,size=64m,nosuid
```

Cette option réduit certains risques
d'élévation de privilèges liés aux
fichiers exécutables.


#### 7.9.7 L'option nodev

L'option `nodev` empêche l'interprétation
des fichiers spéciaux de périphériques
présents dans le système de fichiers.

Exemple :

```bash
--tmpfs /cache:rw,size=64m,nodev
```

Un répertoire destiné au stockage
de fichiers temporaires n'a généralement
pas besoin de permettre l'utilisation
de fichiers de périphériques.


#### 7.9.8 Combiner les options de sécurité

Les différentes options peuvent
être utilisées simultanément.

```bash
docker run -dit \
    --name stockage-tmpfs-secure \
    --user 1000:1000 \
    --memory=256m \
    --tmpfs /cache:rw,size=64m,uid=1000,gid=1000,mode=0700,noexec,nosuid,nodev \
    alpine:latest sh
```

| Option | Objectif |
|---|---|
| rw | Autoriser la lecture et l'écriture. |
| size=64m | Limiter la capacité du montage. |
| uid=1000 | Définir le propriétaire. |
| gid=1000 | Définir le groupe. |
| mode=0700 | Restreindre les permissions. |
| noexec | Interdire l'exécution directe. |
| nosuid | Neutraliser certains mécanismes d'élévation de privilèges. |
| nodev | Interdire l'utilisation des fichiers de périphériques. |

Vérifions les options réellement
appliquées par le noyau :

```bash
docker exec stockage-tmpfs-secure \
    sh -c "mount | grep ' /cache '"
```

Exemple de résultat simplifié :

```text
tmpfs on /cache type tmpfs (rw,nosuid,nodev,noexec,relatime,size=65536k,mode=700,uid=1000,gid=1000)
```

Les options affichées et leur ordre
peuvent varier selon l'environnement.


#### 7.9.9 Utiliser les permissions avec --mount

L'option `--mount` permet également
de définir les permissions initiales
du montage.

```bash
docker run -dit \
    --name stockage-tmpfs-mode \
    --mount type=tmpfs,target=/cache,tmpfs-size=67108864,tmpfs-mode=0700 \
    alpine:latest sh
```

| Syntaxe --tmpfs | Syntaxe --mount |
|---|---|
| size=64m | tmpfs-size=67108864 |
| mode=0700 | tmpfs-mode=0700 |

L'option `--tmpfs` est particulièrement
pratique lorsque plusieurs options
de montage Linux doivent être définies.


#### 7.9.10 Synthèse des options de montage

| Option | Description |
|---|---|
| rw | Montage en lecture et écriture. |
| ro | Montage en lecture seule. |
| size | Capacité maximale. |
| mode | Permissions initiales. |
| uid | Identifiant du propriétaire. |
| gid | Identifiant du groupe. |
| noexec | Interdiction de l'exécution directe. |
| nosuid | Neutralisation des bits SetUID et SetGID et des capacités de fichiers. |
| nodev | Interdiction de l'utilisation des fichiers de périphériques. |

!!! success "À retenir"
    La sécurité d'un montage tmpfs repose
    sur plusieurs mécanismes complémentaires :

    - Les permissions Linux.
    - L'identité du processus.
    - Les options de montage.
    - Les limites de ressources.
    - La configuration de sécurité du conteneur.



### 7.10 Cas d'utilisation en production

Les montages tmpfs sont particulièrement
adaptés aux applications qui génèrent
des données temporaires.


#### 7.10.1 Cache applicatif

Une application peut utiliser un
répertoire temporaire pour enregistrer
des données facilement reconstructibles.

```mermaid
flowchart LR
    A["Application"]
    B["/cache"]
    C["tmpfs"]
    D["RAM / mémoire virtuelle"]

    A --> B
    B --> C
    C --> D

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A,B app
    class C,D memory
```

Exemples :

- Cache de calcul.
- Résultats intermédiaires.
- Fichiers facilement reconstructibles.
- Cache de traitement d'images.

La disparition de ces données après
un redémarrage ne doit pas compromettre
le fonctionnement de l'application.


#### 7.10.2 Traitement temporaire de fichiers

Une application peut recevoir un fichier,
le traiter puis enregistrer uniquement
le résultat final dans un stockage
persistant.

```mermaid
flowchart TD
    A["Fichier reçu"]
    B["Application"]
    C["/tmp/work"]
    D["Montage tmpfs"]
    E["Traitement"]
    F["Résultat final"]
    G["Volume Docker persistant"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef persistent fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,E process
    class D memory
    class F,G persistent
```

Cette architecture permet de distinguer
les données temporaires des résultats
devant être conservés.


#### 7.10.3 Fichiers d'exécution

Certaines applications Linux utilisent
des répertoires temporaires pour stocker :

- Des fichiers PID.
- Des fichiers de verrouillage.
- Des sockets Unix.
- Des fichiers d'état temporaires.

Les répertoires `/run` et `/tmp`
peuvent être adaptés à ce type
d'utilisation.

Il faut cependant vérifier les besoins
de l'application avant de monter un
tmpfs sur un répertoire existant.


#### 7.10.4 Utiliser un conteneur en lecture seule

Docker permet de rendre la couche
racine du conteneur accessible
uniquement en lecture.

Cette configuration est obtenue
avec l'option `--read-only`.

Certaines applications ont néanmoins
besoin d'écrire des fichiers temporaires.

Un montage tmpfs permet d'autoriser
ces écritures uniquement dans des
répertoires spécifiques.

```bash
docker run -dit \
    --name stockage-readonly \
    --read-only \
    --user 1000:1000 \
    --tmpfs /tmp:rw,size=32m,mode=1777,noexec,nosuid,nodev \
    alpine:latest sh
```

Essayons d'écrire dans `/etc` :

```bash
docker exec stockage-readonly \
    touch /etc/test.txt
```

L'écriture doit échouer.

Essayons maintenant d'écrire dans `/tmp` :

```bash
docker exec stockage-readonly \
    touch /tmp/test.txt
```

L'écriture doit réussir.


#### 7.10.5 Architecture d'un conteneur en lecture seule

```mermaid
flowchart TD
    A["Conteneur Docker"]
    B["Application non-root"]

    C["Système de fichiers racine"]
    D["/etc"]
    E["/usr"]
    F["/tmp"]

    G["Lecture seule"]
    H["tmpfs - Lecture / Écriture"]

    A --> B

    B --> C
    B --> F

    C --> D
    C --> E
    C --> G

    F --> H

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef readonly fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A,B container
    class C,D,E,G readonly
    class F,H memory
```

Cette approche réduit les possibilités
de modification du système de fichiers
racine du conteneur.

Les montages explicitement configurés
peuvent cependant rester accessibles
en écriture.


#### 7.10.6 Combiner plusieurs mécanismes de stockage

Une application peut utiliser
simultanément plusieurs mécanismes
de stockage.

Exemple d'architecture :

| Répertoire | Mécanisme | Utilisation |
|---|---|---|
| /app | Image Docker | Code applicatif |
| /config | Bind Mount en lecture seule | Configuration |
| /data | Volume Docker | Données persistantes |
| /cache | tmpfs | Cache temporaire |
| /tmp | tmpfs | Fichiers temporaires |

```mermaid
flowchart TD
    A["Application Docker"]

    B["/app"]
    C["/config"]
    D["/data"]
    E["/cache"]
    F["/tmp"]

    G["Image Docker"]
    H["Configuration sur l'hôte"]
    I["Volume Docker"]
    J["Mémoire virtuelle Linux"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F

    B --> G
    C -->|Lecture seule| H
    D -->|Lecture / Écriture| I
    E --> J
    F --> J

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef persistent fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A,B,G container
    class C,H bind
    class D,I persistent
    class E,F,J memory
```

Chaque mécanisme répond à un besoin
spécifique de l'application.


#### 7.10.7 Exemple de configuration complète

Préparons un répertoire de configuration :

```bash
sudo mkdir -p /srv/formation-docker/config
```

Créons un volume pour les données :

```bash
docker volume create vol-application
```

Exemple de création d'un conteneur :

```bash
docker run -dit \
    --name application-stockage \
    --read-only \
    --memory=256m \
    --mount type=volume,source=vol-application,target=/data \
    --mount type=bind,source=/srv/formation-docker/config,target=/config,readonly \
    --tmpfs /cache:rw,size=64m,noexec,nosuid,nodev \
    --tmpfs /tmp:rw,size=32m,mode=1777,noexec,nosuid,nodev \
    alpine:latest sh
```

Cette configuration permet de combiner :

- Un système de fichiers racine en lecture seule.
- Un volume pour les données persistantes.
- Un Bind Mount pour les configurations.
- Un montage tmpfs pour le cache.
- Un montage tmpfs pour les fichiers temporaires.
- Une limite globale de mémoire.

Il s'agit d'un exemple d'architecture
pédagogique et non d'une configuration
universelle de production.

Les permissions, les limites et les
points de montage doivent être adaptés
aux besoins de chaque application.


#### 7.10.8 Vérifier les différents stockages

Pour consulter les montages persistants :

```bash
docker inspect application-stockage \
    --format '{{json .Mounts}}' | jq .
```

Pour consulter les montages tmpfs
déclarés avec l'option `--tmpfs` :

```bash
docker inspect application-stockage \
    --format '{{json .HostConfig.Tmpfs}}' | jq .
```

Pour vérifier le mode lecture seule
du système de fichiers racine :

```bash
docker inspect application-stockage \
    --format '{{.HostConfig.ReadonlyRootfs}}'
```

Résultat attendu :

```text
true
```

Pour vérifier les montages réellement
visibles depuis le conteneur :

```bash
docker exec application-stockage mount
```

Pour vérifier les capacités des différents
systèmes de fichiers :

```bash
docker exec application-stockage \
    df -h /data /config /cache /tmp
```

!!! tip "Approche Infrastructure et DevOps"
    Une architecture de stockage doit
    être conçue en fonction du rôle
    de chaque répertoire.

    Toutes les données d'une application
    ne nécessitent pas le même mécanisme
    de stockage.



### 7.11 Comparaison des mécanismes de stockage

Nous avons maintenant étudié les
principaux mécanismes de stockage
disponibles dans Docker.


#### 7.11.1 Comparaison générale

| Critère | Couche d'écriture | Volume Docker | Bind Mount | tmpfs |
|---|---|---|---|---|
| Gestion | Docker | Docker | Administrateur | Docker et Linux |
| Persistance après arrêt | Oui | Oui | Oui | Non |
| Persistance après suppression classique du conteneur | Non | Oui | Oui | Non |
| Partage entre conteneurs | Non directement | Oui | Oui | Non nativement |
| Lecture seule configurable | Oui | Oui | Oui | Oui |
| Stockage principal | Stockage du moteur Docker | Stockage du volume | Système de fichiers source | Mémoire virtuelle |
| Limite de taille dédiée | Selon le pilote | Selon le pilote | Selon le système de fichiers | Oui |
| Dépendance à un chemin de l'hôte | Indirecte | Faible avec un volume local standard | Forte | Non |
| Sauvegarde indépendante | Peu adaptée | Oui | Oui | Généralement non nécessaire |


#### 7.11.2 Comparaison des performances

Les performances dépendent notamment :

- Du système de fichiers.
- Du matériel de stockage.
- Du pilote de stockage Docker.
- De la mémoire disponible.
- De la charge du serveur.
- De la taille et du nombre de fichiers.
- Du comportement de l'application.

Un montage tmpfs peut offrir de
bonnes performances pour certaines
opérations temporaires.

Cependant, il peut également augmenter
la pression mémoire du système.

Les volumes et les Bind Mounts
permettent généralement d'éviter
le mécanisme de Copy-on-Write de
la couche d'écriture pour les données
stockées dans leurs points de montage.

!!! note "Performances"
    Il n'existe pas de classement
    universel des performances entre
    les mécanismes de stockage.

    Des mesures doivent être réalisées
    avec une charge représentative
    de l'application.


#### 7.11.3 Choisir le mécanisme adapté

```mermaid
flowchart TD
    A["Besoin de stockage"]

    B{"Données à conserver après remplacement du conteneur ?"}

    C{"Chemin précis sur le serveur hôte nécessaire ?"}
    D{"Stockage temporaire en mémoire souhaité ?"}

    E["Bind Mount"]
    F["Volume Docker"]
    G["Montage tmpfs"]
    H["Couche d'écriture"]

    A --> B

    B -->|Oui| C
    B -->|Non| D

    C -->|Oui| E
    C -->|Non| F

    D -->|Oui| G
    D -->|Non| H

    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef persistent fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A,H container
    class B,C,D decision
    class E,F persistent
    class G memory
```

Ce schéma constitue une aide à la
décision simplifiée.

D'autres contraintes peuvent intervenir,
notamment la sécurité, les performances,
la disponibilité et la sauvegarde.


#### 7.11.4 Exemples de choix en entreprise

| Besoin | Mécanisme recommandé |
|---|---|
| Données PostgreSQL | Volume Docker |
| Données MySQL | Volume Docker |
| Fichiers utilisateurs Django | Volume Docker |
| Configuration Nginx | Bind Mount en lecture seule |
| Code source en développement | Bind Mount |
| Cache applicatif reconstructible | tmpfs |
| Fichiers temporaires | tmpfs |
| Fichiers PID temporaires | tmpfs |
| Modifications jetables du conteneur | Couche d'écriture |
| Données Grafana persistantes | Volume Docker |

Ces recommandations doivent être adaptées
à l'architecture et aux contraintes
de chaque environnement.



### 7.12 Sécurité et bonnes pratiques

L'utilisation de tmpfs doit respecter
certaines règles afin de garantir
la stabilité et la sécurité du serveur.


#### 7.12.1 Limiter systématiquement la taille

Il est recommandé de définir une
capacité maximale adaptée au besoin.

```bash
--tmpfs /cache:rw,size=64m
```

Une limite explicite facilite la
gestion des ressources.


#### 7.12.2 Définir une limite mémoire globale

```bash
--memory=256m
```

Cette limite doit prendre en compte :

- Les processus applicatifs.
- Les données temporaires.
- Les bibliothèques chargées.
- Les autres allocations mémoire.

Une limite tmpfs ne remplace pas
une limite mémoire globale.


#### 7.12.3 Appliquer le principe du moindre privilège

Lorsque cela est possible :

- Exécuter les applications sans root.
- Restreindre les permissions du montage.
- Utiliser noexec lorsque l'exécution directe est inutile.
- Utiliser nosuid lorsque cela est compatible.
- Utiliser nodev lorsque cela est compatible.
- Limiter les répertoires accessibles en écriture.


#### 7.12.4 Ne pas stocker de données critiques

Les montages tmpfs ne doivent pas
constituer l'unique emplacement
de données importantes.

Exemples de données à conserver
dans un stockage persistant :

- Bases de données.
- Documents utilisateurs.
- Sauvegardes.
- Configurations non reconstructibles.
- Journaux nécessitant une conservation.
- Résultats de traitements importants.


#### 7.12.5 Attention aux répertoires existants

Lorsqu'un montage tmpfs est créé
sur un répertoire contenant déjà
des fichiers dans l'image Docker,
ces fichiers deviennent masqués
pendant la présence du montage.

```mermaid
flowchart TD
    A["Image Docker"]
    B["/app/data"]
    C["Fichiers présents dans l'image"]

    D["Montage tmpfs sur /app/data"]
    E["Nouveau système de fichiers vide"]
    F["Fichiers de l'image masqués"]

    A --> B
    B --> C

    D --> B
    D --> E
    C -.-> F

    classDef image fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8
    classDef warning fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B,C image
    class D,E memory
    class F warning
```

Les fichiers d'origine ne sont pas
nécessairement supprimés.

Ils sont simplement masqués par
le nouveau système de fichiers.

Il faut donc vérifier le contenu
des répertoires avant de définir
les points de montage.


#### 7.12.6 Surveiller les ressources

| Élément | Commande |
|---|---|
| Mémoire du serveur | free -h |
| Swap | swapon --show |
| Mémoire des conteneurs | docker stats |
| Capacité du tmpfs | df -h |
| Options de montage | mount |
| Configuration Docker | docker inspect |
| Événements OOM | journalctl -k |

Dans un environnement de production,
ces informations peuvent également
être collectées par des outils de
supervision comme Prometheus et Grafana.


#### 7.12.7 Anticiper la perte des données temporaires

L'application doit pouvoir :

- Recréer son cache après un redémarrage.
- Initialiser ses répertoires temporaires.
- Gérer les erreurs d'écriture.
- Supporter la disparition des fichiers temporaires.
- Fonctionner avec des limites de ressources.

Les permissions et les propriétaires
du montage doivent également être
vérifiés après un redémarrage si
l'application dépend de leur configuration.


#### 7.12.8 Checklist de mise en production

| Vérification | Objectif |
|---|---|
| Données réellement temporaires | Éviter la perte de données critiques. |
| Taille maximale définie | Limiter la consommation du tmpfs. |
| Limite mémoire adaptée | Protéger les ressources du serveur. |
| Permissions vérifiées | Restreindre les accès. |
| Utilisateur non-root | Réduire les privilèges. |
| Options de sécurité adaptées | Réduire les risques. |
| Politique de swap vérifiée | Maîtriser la pagination des données. |
| Supervision disponible | Détecter les saturations. |
| Redémarrage maîtrisé | Garantir la reconstruction des données temporaires. |

!!! success "Bonne pratique"
    Un montage tmpfs doit répondre
    à un besoin précis.

    Il ne doit pas être utilisé
    uniquement dans le but supposé
    d'améliorer les performances
    sans prendre en compte les
    ressources mémoire disponibles.



### 7.13 Commandes à retenir

| Commande | Description |
|---|---|
| docker run --tmpfs | Créer un montage tmpfs. |
| docker run --mount type=tmpfs | Déclarer explicitement un montage tmpfs. |
| docker inspect | Inspecter la configuration du conteneur. |
| docker exec | Exécuter une commande dans le conteneur. |
| docker stats | Surveiller les ressources des conteneurs. |
| docker diff | Observer les modifications de la couche d'écriture. |
| docker stop | Arrêter un conteneur et perdre ses données tmpfs. |
| docker start | Démarrer le conteneur avec un nouveau tmpfs. |
| docker restart | Redémarrer le conteneur. |
| docker pause | Suspendre les processus sans démonter le tmpfs. |
| docker unpause | Reprendre les processus. |
| mount | Consulter les montages Linux. |
| df -h | Vérifier la capacité du système de fichiers. |
| free -h | Consulter les ressources mémoire. |
| swapon --show | Identifier les espaces de swap actifs. |
| ls -ldn | Vérifier les permissions et propriétaires numériques. |
| id | Identifier l'utilisateur et ses groupes. |


#### Exemples de syntaxe

Montage tmpfs simple :

```bash
docker run -dit \
    --name exemple-tmpfs \
    --tmpfs /cache \
    alpine:latest sh
```

Montage avec limitation de taille :

```bash
docker run -dit \
    --name exemple-tmpfs-size \
    --tmpfs /cache:rw,size=64m \
    alpine:latest sh
```

Montage avec syntaxe explicite :

```bash
docker run -dit \
    --name exemple-tmpfs-mount \
    --mount type=tmpfs,target=/cache,tmpfs-size=67108864 \
    alpine:latest sh
```

Montage avec permissions et sécurité :

```bash
docker run -dit \
    --name exemple-tmpfs-secure \
    --user 1000:1000 \
    --memory=256m \
    --tmpfs /cache:rw,size=64m,uid=1000,gid=1000,mode=0700,noexec,nosuid,nodev \
    alpine:latest sh
```



### 7.14 Conclusion

Cette section nous a permis de comprendre
le fonctionnement des montages tmpfs
dans Docker.

Les principales notions étudiées sont
les suivantes :

- Le fonctionnement du stockage temporaire.
- L'utilisation de la mémoire virtuelle Linux.
- La création de montages avec --tmpfs.
- La création de montages avec --mount.
- L'inspection des montages.
- La limitation de la capacité.
- L'isolation des données temporaires.
- Le cycle de vie des données.
- La gestion de la mémoire et du swap.
- Les permissions Linux.
- Les options de sécurité.
- Les conteneurs en lecture seule.
- La combinaison de plusieurs mécanismes de stockage.
- Les bonnes pratiques en production.


#### Synthèse des mécanismes étudiés

```mermaid
flowchart TD
    A["Stockage Docker"]

    B["Volumes Docker"]
    C["Bind Mounts"]
    D["Montages tmpfs"]

    E["Données persistantes"]
    F["Fichiers du serveur hôte"]
    G["Données temporaires"]

    H["Bases de données"]
    I["Configurations et code source"]
    J["Cache et fichiers temporaires"]

    A --> B
    A --> C
    A --> D

    B --> E
    C --> F
    D --> G

    E --> H
    F --> I
    G --> J

    classDef docker fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef volume fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef bind fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A docker
    class B,E,H volume
    class C,F,I bind
    class D,G,J memory
```

!!! success "À retenir"
    Les volumes Docker sont généralement
    adaptés aux données persistantes
    des applications.

    Les Bind Mounts permettent d'accéder
    aux fichiers et répertoires du
    serveur hôte.

    Les montages tmpfs sont adaptés
    aux données temporaires qui peuvent
    disparaître après l'arrêt du conteneur.

    Une architecture Docker peut combiner
    ces trois mécanismes afin de répondre
    aux besoins spécifiques d'une application.




## 8. Gestion des permissions et des droits d'accès dans Docker

La gestion des permissions constitue un élément
fondamental de l'administration des conteneurs Docker.

Une mauvaise configuration des droits d'accès peut
empêcher une application de fonctionner correctement
ou introduire des risques de sécurité.

Docker s'appuie sur les mécanismes de permissions
du noyau Linux pour contrôler les accès aux fichiers
et aux répertoires.


### 8.1 Comprendre les permissions dans Docker

#### 8.1.1 Principe de fonctionnement

Un conteneur Docker possède son propre environnement
d'exécution, mais partage le noyau Linux du serveur hôte.

Les processus exécutés dans les conteneurs sont
soumis aux mécanismes de contrôle d'accès Linux.

Ces mécanismes reposent notamment sur :

- Les utilisateurs.
- Les groupes.
- Les identifiants UID et GID.
- Les propriétaires des fichiers.
- Les permissions Linux.
- Les capacités Linux.
- Les mécanismes de sécurité du noyau.
- Les options de montage.


#### 8.1.2 Architecture des permissions

```mermaid
flowchart TD
    A["Serveur hôte Linux"]
    B["Noyau Linux"]
    C["Contrôle des accès"]

    D["Conteneur Docker"]
    E["Processus applicatif"]
    F["UID et GID"]

    G["Volume Docker"]
    H["Bind Mount"]
    I["tmpfs"]

    A --> B
    B --> C

    D --> E
    E --> F
    F --> C

    C --> G
    C --> H
    C --> I

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef security fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,D,E host
    class C,F security
    class G,H,I storage
```

Lorsqu'un processus tente d'accéder à un fichier,
le noyau vérifie si cet accès est autorisé.

L'isolation du conteneur ne dispense donc pas
de gérer correctement les permissions Linux.


#### 8.1.3 Les principaux problèmes rencontrés

| Erreur | Cause possible |
|---|---|
| Permission denied | Permissions insuffisantes ou restriction de sécurité. |
| Read-only file system | Système de fichiers monté en lecture seule. |
| Operation not permitted | Opération interdite par les privilèges ou le noyau. |
| No space left on device | Espace, inodes ou capacité du montage épuisés. |
| No such file or directory | Fichier absent ou chemin incorrect. |

Ces erreurs doivent être distinguées afin
d'appliquer une correction adaptée.

!!! warning "Attention"
    Une erreur d'accès à un fichier ne signifie
    pas systématiquement qu'il faut modifier
    ses permissions avec chmod.



### 8.2 Comprendre les UID et GID

#### 8.2.1 Identifiant utilisateur UID

UID signifie User Identifier.

Il s'agit d'un identifiant numérique permettant
au noyau Linux d'identifier un utilisateur.

| Utilisateur | UID possible |
|---|---:|
| root | 0 |
| www-data | 33 |
| Utilisateur standard | 1000 |
| Utilisateur applicatif | 1001 |

À l'exception de root, les valeurs présentées
sont des exemples et peuvent varier selon
la distribution et sa configuration.


#### 8.2.2 Identifiant de groupe GID

GID signifie Group Identifier.

Il permet d'identifier un groupe Linux.

Un utilisateur possède :

- Un groupe principal.
- Éventuellement plusieurs groupes supplémentaires.

Ces groupes peuvent lui permettre d'accéder
à des fichiers appartenant à d'autres utilisateurs.


#### 8.2.3 Identifier un utilisateur sur le serveur hôte

```bash
id
```

Exemple de résultat simplifié :

```text
uid=1000(dev) gid=1000(dev) groups=1000(dev),27(sudo)
```

| Champ | Description |
|---|---|
| uid | Identifiant utilisateur. |
| gid | Identifiant du groupe principal. |
| groups | Liste des groupes de l'utilisateur. |

Pour afficher uniquement l'UID :

```bash
id -u
```

Pour afficher uniquement le GID :

```bash
id -g
```

Pour afficher les groupes :

```bash
id -G
```


#### 8.2.4 Identifier un utilisateur dans un conteneur

```bash
docker run --rm alpine:latest id
```

Résultat attendu :

```text
uid=0(root) gid=0(root) groups=0(root),...
```

Par défaut, l'image Alpine utilisée dans
cet exemple exécute ses processus avec
l'utilisateur root.

Ce comportement dépend de la configuration
de chaque image Docker.


#### 8.2.5 Comparaison entre l'hôte et le conteneur

```mermaid
flowchart LR
    subgraph HOST["Serveur hôte"]
        A["Utilisateur dev"]
        B["UID 1000 - GID 1000"]
        A --> B
    end

    subgraph CONTAINER["Conteneur Docker"]
        C["Utilisateur application"]
        D["UID 1000 - GID 1000"]
        C --> D
    end

    E["Contrôle des permissions Linux"]

    B --> E
    D --> E

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef kernel fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B host
    class C,D container
    class E kernel
```

Dans une configuration Docker classique,
sans remappage des identifiants utilisateurs,
le noyau utilise les identifiants numériques
pour contrôler les permissions des fichiers.

Deux utilisateurs peuvent donc porter
des noms différents tout en possédant
le même UID.

| Environnement | Utilisateur | UID |
|---|---|---:|
| Serveur hôte | dev | 1000 |
| Conteneur | application | 1000 |

!!! success "À retenir"
    Les noms des utilisateurs ne sont pas
    suffisants pour comparer les permissions.

    Il faut également vérifier les UID et GID.

    Avec Docker rootless ou userns-remap,
    les identifiants peuvent être remappés
    entre le conteneur et le serveur hôte.



### 8.3 Comprendre les permissions Linux

#### 8.3.1 Les catégories de permissions

Linux distingue trois catégories :

| Catégorie | Signification |
|---|---|
| u | Propriétaire du fichier. |
| g | Groupe propriétaire. |
| o | Autres utilisateurs. |

Chaque catégorie peut disposer de trois droits :

| Permission | Valeur | Description |
|---|---:|---|
| r | 4 | Lecture. |
| w | 2 | Écriture. |
| x | 1 | Exécution ou traversée. |


#### 8.3.2 Interpréter les permissions

Exemple :

```text
-rw-r--r-- 1 root root 25 formation.txt
```

Décomposition :

```text
-    rw-    r--    r--
     user   group  others
```

| Catégorie | Permissions |
|---|---|
| Propriétaire | Lecture et écriture. |
| Groupe | Lecture uniquement. |
| Autres | Lecture uniquement. |

La valeur numérique correspondante est 644.


#### 8.3.3 Permissions numériques

| Mode | Propriétaire | Groupe | Autres |
|---|---|---|---|
| 600 | rw- | --- | --- |
| 640 | rw- | r-- | --- |
| 644 | rw- | r-- | r-- |
| 700 | rwx | --- | --- |
| 750 | rwx | r-x | --- |
| 755 | rwx | r-x | r-x |
| 770 | rwx | rwx | --- |
| 777 | rwx | rwx | rwx |


#### 8.3.4 Différence entre fichiers et répertoires

Les permissions ne possèdent pas exactement
la même signification pour un fichier
et pour un répertoire.

| Permission | Fichier | Répertoire |
|---|---|---|
| r | Lire le contenu. | Lister les noms des entrées. |
| w | Modifier le contenu. | Créer, supprimer ou renommer des entrées, avec les droits nécessaires. |
| x | Exécuter le fichier. | Traverser le répertoire. |

Pour accéder à un fichier, un utilisateur
doit notamment pouvoir traverser les
répertoires parents.

La suppression d'un fichier dépend principalement
des permissions du répertoire qui le contient,
et non uniquement des permissions du fichier.


#### 8.3.5 Modifier les permissions avec chmod

```bash
chmod 640 formation.txt
```

Syntaxe symbolique :

```bash
chmod u=rw,g=r,o= formation.txt
```

Ajouter une permission d'exécution :

```bash
chmod u+x script.sh
```

Supprimer les droits d'écriture du groupe :

```bash
chmod g-w formation.txt
```


#### 8.3.6 Modifier le propriétaire avec chown

```bash
sudo chown 1000:1000 formation.txt
```

Cette commande attribue :

- L'UID 1000 au propriétaire.
- Le GID 1000 au groupe propriétaire.

Il est également possible d'utiliser
des noms d'utilisateurs et de groupes
lorsqu'ils existent dans le système.

```bash
sudo chown dev:dev formation.txt
```


#### 8.3.7 Modifier le groupe avec chgrp

```bash
sudo chgrp 1000 formation.txt
```

Cette commande modifie uniquement
le groupe propriétaire du fichier.


#### 8.3.8 Comprendre le umask

Le umask détermine les permissions retirées
lors de la création de nouveaux fichiers
et répertoires.

```bash
umask
```

Exemple :

```text
0022
```

| umask | Fichiers classiques | Répertoires |
|---|---|---|
| 0022 | 644 | 755 |
| 0002 | 664 | 775 |
| 0027 | 640 | 750 |
| 0077 | 600 | 700 |

Ces valeurs supposent que l'application
demande les permissions initiales classiques
de 666 pour les fichiers et 777 pour
les répertoires.

Une application peut demander des permissions
initiales plus restrictives.


#### 8.3.9 Observer les permissions numériques

```bash
ls -ln formation.txt
```

Exemple :

```text
-rw-r----- 1 1000 1000 25 formation.txt
```

Pour obtenir des informations détaillées :

```bash
stat formation.txt
```

Pour afficher uniquement les informations utiles :

```bash
stat -c '%n UID=%u GID=%g MODE=%a' formation.txt
```

Résultat attendu :

```text
formation.txt UID=1000 GID=1000 MODE=640
```

!!! tip "Diagnostic Docker"
    L'utilisation de ls -ln et stat est
    particulièrement utile lorsque les noms
    d'utilisateurs diffèrent entre le serveur
    hôte et les conteneurs.



### 8.4 Gestion des permissions avec les volumes Docker

Les volumes Docker possèdent également
des propriétaires et des permissions Linux.

Le montage d'un volume ne garantit pas
automatiquement que tous les processus
pourront y écrire.


#### 8.4.1 Créer un volume dédié

```bash
docker volume create vol-permissions
```

```bash
docker volume inspect vol-permissions
```

Ce volume sera utilisé uniquement pour
les exemples de gestion des permissions.


#### 8.4.2 Initialiser les permissions du volume

```bash
docker run --rm \
    --mount type=volume,source=vol-permissions,target=/data \
    alpine:latest \
    sh -c 'chown 0:0 /data && chmod 755 /data'
```

Le répertoire racine du volume appartient
désormais à root avec les permissions 755.


#### 8.4.3 Créer un fichier avec root

```bash
docker run --rm \
    -v vol-permissions:/data \
    alpine:latest \
    sh -c 'echo "Formation Docker" > /data/formation.txt && chmod 644 /data/formation.txt'
```

Vérifions les permissions :

```bash
docker run --rm \
    -v vol-permissions:/data \
    alpine:latest \
    ls -ln /data
```

Exemple de résultat attendu :

```text
-rw-r--r-- 1 0 0 17 formation.txt
```

Le fichier appartient à l'UID 0
et au GID 0.


#### 8.4.4 Accéder au volume avec un utilisateur non-root

```bash
docker run --rm \
    --user 1000:1000 \
    -v vol-permissions:/data \
    alpine:latest \
    cat /data/formation.txt
```

Résultat attendu :

```text
Formation Docker
```

La lecture est autorisée grâce
aux permissions 644 du fichier
et 755 du répertoire.


#### 8.4.5 Tester l'écriture

```bash
docker run --rm \
    --user 1000:1000 \
    -v vol-permissions:/data \
    alpine:latest \
    touch /data/test.txt
```

Résultat attendu :

```text
touch: /data/test.txt: Permission denied
```

Le répertoire appartient à root
et les autres utilisateurs ne disposent
pas du droit d'écriture.


#### 8.4.6 Architecture du problème

```mermaid
flowchart TD
    A["Conteneur root"]
    B["UID 0 - GID 0"]

    C["Conteneur applicatif"]
    D["UID 1000 - GID 1000"]

    E["Volume vol-permissions"]
    F["Propriétaire 0:0"]
    G["Permissions 755"]

    A --> B
    C --> D

    B -->|Lecture et écriture| E
    D -->|Lecture autorisée| E
    D -.->|Écriture refusée| E

    E --> F
    E --> G

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef permission fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B,C,D container
    class E storage
    class F,G permission
```


#### 8.4.7 Corriger les permissions

Dans cet exemple, le volume est exclusivement
destiné à une application utilisant l'UID 1000.

Nous pouvons donc lui attribuer la propriété
du répertoire et du fichier.

```bash
docker run --rm \
    -v vol-permissions:/data \
    alpine:latest \
    sh -c 'chown 1000:1000 /data /data/formation.txt && chmod 750 /data && chmod 640 /data/formation.txt'
```

Cette opération est réalisée avec
un conteneur temporaire.

Elle évite de modifier directement
les répertoires internes du moteur Docker.


#### 8.4.8 Vérifier la correction

```bash
docker run --rm \
    --user 1000:1000 \
    -v vol-permissions:/data \
    alpine:latest \
    sh -c 'echo "Ecriture autorisee" > /data/test.txt && cat /data/test.txt'
```

Résultat attendu :

```text
Ecriture autorisee
```

Vérifions les propriétaires :

```bash
docker run --rm \
    -v vol-permissions:/data \
    alpine:latest \
    ls -ln /data
```


#### 8.4.9 Architecture après correction

```mermaid
flowchart TD
    A["Application Docker"]
    B["UID 1000 - GID 1000"]

    C["Volume vol-permissions"]
    D["Propriétaire 1000:1000"]
    E["Répertoire 750"]

    F["formation.txt"]
    G["test.txt"]

    A --> B
    B -->|Lecture et écriture autorisées| C

    C --> D
    C --> E
    C --> F
    C --> G

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef permission fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B container
    class C,F,G storage
    class D,E permission
```


#### 8.4.10 Observer le résultat depuis le serveur hôte

Dans notre environnement de formation zone-B24,
Docker utilise un volume logique LVM dédié,
monté sur /var/lib/docker.

Pour identifier le chemin réel du volume :

```bash
docker volume inspect vol-permissions \
    --format '{{.Mountpoint}}'
```

Chemin attendu dans notre environnement :

```text
/var/lib/docker/volumes/vol-permissions/_data
```

Pour consulter les propriétaires numériques :

```bash
sudo ls -lan /var/lib/docker/volumes/vol-permissions/_data/
```

!!! warning "Répertoires internes de Docker"
    L'inspection directe des répertoires internes
    de Docker est utilisée ici à des fins pédagogiques.

    Il est préférable de manipuler les données
    des volumes à travers des conteneurs.

    Il ne faut pas modifier globalement les
    permissions de /var/lib/docker.



### 8.5 Gestion des permissions avec les Bind Mounts

Contrairement aux volumes gérés par Docker,
les Bind Mounts utilisent directement des
fichiers et répertoires du serveur hôte.

Les permissions du chemin source jouent donc
un rôle essentiel.


#### 8.5.1 Préparer un répertoire de démonstration

```bash
sudo mkdir -p /srv/formation-docker/permissions
```

```bash
sudo chown root:root /srv/formation-docker/permissions
sudo chmod 755 /srv/formation-docker/permissions
```

Vérifions les permissions :

```bash
ls -ldn /srv/formation-docker/permissions
```

Exemple de résultat :

```text
drwxr-xr-x 2 0 0 4096 /srv/formation-docker/permissions
```


#### 8.5.2 Monter le répertoire dans un conteneur

```bash
docker run -dit \
    --name stockage-bind-permissions \
    --user 1000:1000 \
    --mount type=bind,source=/srv/formation-docker/permissions,target=/data \
    alpine:latest sh
```

Vérifions l'utilisateur :

```bash
docker exec stockage-bind-permissions id
```

Résultat attendu :

```text
uid=1000 gid=1000
```


#### 8.5.3 Tester l'écriture

```bash
docker exec stockage-bind-permissions \
    touch /data/formation.txt
```

Résultat attendu :

```text
touch: /data/formation.txt: Permission denied
```


#### 8.5.4 Comprendre l'origine du problème

```mermaid
flowchart LR
    subgraph HOST["Serveur hôte"]
        A["/srv/formation-docker/permissions"]
        B["UID 0 - GID 0"]
        C["Permissions 755"]
        A --> B
        A --> C
    end

    subgraph CONTAINER["Conteneur"]
        D["/data"]
        E["Processus UID 1000"]
        E --> D
    end

    D -->|Bind Mount| A
    E -.->|Écriture refusée| A

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef permission fill:#fef3c7,stroke:#d97706,color:#92400e

    class A host
    class B,C permission
    class D,E container
```

Le processus du conteneur ne possède
pas les permissions nécessaires sur
le répertoire du serveur hôte.


#### 8.5.5 Corriger les permissions depuis l'hôte

Dans cet exemple, le répertoire est
exclusivement réservé à notre application.

```bash
sudo chown 1000:1000 /srv/formation-docker/permissions
sudo chmod 750 /srv/formation-docker/permissions
```

Vérifions la modification :

```bash
ls -ldn /srv/formation-docker/permissions
```

Résultat attendu :

```text
drwxr-x--- 2 1000 1000 4096 /srv/formation-docker/permissions
```


#### 8.5.6 Vérifier l'écriture depuis le conteneur

```bash
docker exec stockage-bind-permissions sh -c \
    'echo "Formation Docker" > /data/formation.txt'
```

```bash
docker exec stockage-bind-permissions \
    cat /data/formation.txt
```

Résultat attendu :

```text
Formation Docker
```

Depuis le serveur hôte :

```bash
ls -ln /srv/formation-docker/permissions/
```

Le fichier créé depuis le conteneur
appartient à l'UID 1000, dans notre
configuration sans remappage des UID.


#### 8.5.7 Vérifier les permissions des répertoires parents

Depuis le serveur hôte :

```bash
namei -l /srv/formation-docker/permissions/formation.txt
```

Cette commande permet d'afficher les permissions
de chaque composant du chemin source.

Elle est particulièrement utile pour diagnostiquer
un accès refusé depuis le serveur hôte.

Dans le conteneur, il faut également vérifier
les répertoires parents du chemin de destination.

Le processus du conteneur n'a pas nécessairement
besoin de traverser les répertoires parents
du chemin source de l'hôte après le montage.


#### 8.5.8 Différence entre permissions et lecture seule

Créons un second conteneur :

```bash
docker run -dit \
    --name stockage-bind-permissions-ro \
    --user 1000:1000 \
    --mount type=bind,source=/srv/formation-docker/permissions,target=/data,readonly \
    alpine:latest sh
```

Testons l'écriture :

```bash
docker exec stockage-bind-permissions-ro \
    touch /data/test.txt
```

Résultat attendu :

```text
touch: /data/test.txt: Read-only file system
```

Même si l'utilisateur possède les droits
d'écriture sur le répertoire source,
le montage en lecture seule interdit
les modifications depuis ce conteneur.


#### 8.5.9 Comparaison des restrictions

| Permissions Linux | Montage | Écriture |
|---|---|---|
| Autorisée | RW | Autorisée |
| Refusée | RW | Refusée |
| Autorisée | RO | Refusée |
| Refusée | RO | Refusée |

Ce tableau suppose qu'aucune autre restriction
de sécurité ne bloque l'opération.

!!! success "À retenir"
    Pour autoriser une écriture, les permissions
    Linux et les options de montage doivent
    être compatibles.

    Un montage RW ne contourne pas
    les permissions Linux.

    Un montage RO interdit les écritures
    même lorsque les permissions Linux
    les autoriseraient.



### 8.6 Exécuter un conteneur avec un utilisateur non-root

#### 8.6.1 Pourquoi éviter root ?

L'exécution d'une application avec root
peut augmenter les conséquences d'une
vulnérabilité ou d'une mauvaise configuration.

Un processus non-root dispose généralement
de privilèges plus limités.

Cette approche permet notamment de :

- Réduire les privilèges de l'application.
- Limiter les modifications non autorisées.
- Réduire les risques liés aux volumes partagés.
- Appliquer le principe du moindre privilège.


#### 8.6.2 Utiliser l'option --user

```bash
docker run --rm \
    --user 1000:1000 \
    alpine:latest id
```

Résultat attendu :

```text
uid=1000 gid=1000
```

| Paramètre | Description |
|---|---|
| --user | Définit l'identité du processus. |
| 1000 avant les deux-points | UID. |
| 1000 après les deux-points | GID. |


#### 8.6.3 Utiliser les identifiants du serveur hôte

```bash
docker run --rm \
    --user "$(id -u):$(id -g)" \
    alpine:latest id
```

Cette syntaxe permet de récupérer
dynamiquement les identifiants de
l'utilisateur qui exécute la commande.

Elle est particulièrement utile dans
les environnements de développement
utilisant des Bind Mounts.


#### 8.6.4 Vérifier les limitations d'un utilisateur non-root

```bash
docker run --rm \
    --user 1000:1000 \
    alpine:latest \
    touch /etc/formation.txt
```

Résultat attendu :

```text
touch: /etc/formation.txt: Permission denied
```

L'utilisateur ne dispose pas des droits
nécessaires pour modifier ce répertoire.


#### 8.6.5 Inspecter l'utilisateur configuré

```bash
docker run -dit \
    --name stockage-nonroot \
    --user 1000:1000 \
    alpine:latest sh
```

```bash
docker inspect stockage-nonroot \
    --format '{{.Config.User}}'
```

Résultat attendu :

```text
1000:1000
```

Pour vérifier l'identité réelle
du processus exécuté :

```bash
docker exec stockage-nonroot id
```

La configuration Docker et l'identité
réelle des processus constituent
deux informations complémentaires.


#### 8.6.6 Utiliser docker exec avec un autre utilisateur

```bash
docker exec --user 0:0 \
    stockage-nonroot id
```

Résultat attendu :

```text
uid=0(root) gid=0(root) ...
```

L'option --user de docker exec permet
de sélectionner l'identité du nouveau
processus exécuté dans le conteneur.

Elle ne modifie pas l'identité
du processus principal du conteneur.

!!! warning "Sécurité"
    L'exécution d'un conteneur avec un
    utilisateur non-root ne protège pas
    contre un administrateur disposant
    d'un accès complet au moteur Docker.

    L'accès au socket Docker doit
    être strictement contrôlé.



### 8.7 Définir un utilisateur dans un Dockerfile

Dans un environnement professionnel,
il est préférable de prévoir l'identité
de l'application dès la construction
de l'image.


#### 8.7.1 Créer un utilisateur applicatif

Exemple de Dockerfile basé sur Alpine :

```dockerfile
FROM alpine:latest

RUN addgroup -g 1000 application \
    && adduser -D -u 1000 -G application application

RUN mkdir -p /app /data \
    && chown application:application /app /data \
    && chmod 750 /app /data

WORKDIR /app

USER application

CMD ["sh"]
```


#### 8.7.2 Comprendre les instructions

| Instruction | Description |
|---|---|
| FROM | Définit l'image de base. |
| addgroup | Crée le groupe applicatif. |
| adduser | Crée l'utilisateur applicatif. |
| mkdir | Crée les répertoires nécessaires. |
| chown | Attribue les propriétaires. |
| chmod | Définit les permissions. |
| WORKDIR | Définit le répertoire de travail. |
| USER | Définit l'utilisateur des instructions suivantes et de l'exécution par défaut. |
| CMD | Définit la commande par défaut. |


#### 8.7.3 Construire l'image

Depuis le répertoire contenant le Dockerfile :

```bash
docker build -t alpine-nonroot:v1 .
```


#### 8.7.4 Vérifier l'utilisateur de l'image

```bash
docker image inspect alpine-nonroot:v1 \
    --format '{{.Config.User}}'
```

Résultat attendu :

```text
application
```

```bash
docker run --rm alpine-nonroot:v1 id
```

Résultat attendu :

```text
uid=1000(application) gid=1000(application) ...
```


#### 8.7.5 Copier des fichiers avec COPY --chown

Docker permet d'attribuer directement
un propriétaire aux fichiers copiés
dans une image.

```dockerfile
COPY --chown=1000:1000 . /app/
```

Cette instruction évite de devoir
modifier les propriétaires dans
une instruction RUN supplémentaire.

Il est également possible d'utiliser
des noms lorsque les utilisateurs
et groupes existent déjà dans l'image.

```dockerfile
COPY --chown=application:application . /app/
```


#### 8.7.6 Définir les permissions avec COPY --chmod

```dockerfile
COPY --chown=1000:1000 --chmod=640 config.txt /app/config.txt
```

Cette instruction permet de définir
le propriétaire et les permissions
du fichier lors de sa copie.


#### 8.7.7 Attention aux montages externes

Les permissions définies dans un Dockerfile
ne sont pas nécessairement celles qui seront
visibles après le montage d'un volume
ou d'un Bind Mount.

```mermaid
flowchart TD
    A["Image Docker"]
    B["/data - UID 1000"]
    C["Montage externe"]
    D["Source du montage"]
    E["Propriétaire et permissions de la source"]
    F["Répertoire /data visible"]

    A --> B
    C --> D
    D --> E
    E --> F
    B -.->|Masqué par le montage| F

    classDef image fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef warning fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B image
    class C,D,F storage
    class E warning
```

Pour un Bind Mount ou un volume déjà initialisé,
les permissions de la source sont déterminantes.

Un nouveau volume vide peut être initialisé
à partir du contenu du répertoire de l'image,
selon le comportement de copie de Docker.

!!! success "Bonne pratique"
    Il faut vérifier les permissions des
    répertoires dans l'image Docker, mais
    également celles des stockages montés
    lors de l'exécution du conteneur.



### 8.8 Gestion des groupes supplémentaires

Dans certains environnements, plusieurs
applications doivent accéder à des fichiers
partagés sans utiliser le même UID.


#### 8.8.1 Principe du groupe partagé

Deux applications peuvent utiliser
des utilisateurs différents tout en
appartenant à un groupe commun.

| Application | UID | GID supplémentaire |
|---|---:|---:|
| Application A | 1001 | 2000 |
| Application B | 1002 | 2000 |

Le groupe 2000 permet de contrôler
l'accès aux données partagées.


#### 8.8.2 Architecture du groupe partagé

```mermaid
flowchart TD
    A["Application A - UID 1001"]
    B["Application B - UID 1002"]

    C["Groupe partagé GID 2000"]
    D["Répertoire partagé"]
    E["Groupe propriétaire 2000"]
    F["Permissions 2770"]

    A --> C
    B --> C
    C -->|Lecture et écriture| D

    D --> E
    D --> F

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef group fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B app
    class C,E,F group
    class D storage
```


#### 8.8.3 Préparer un répertoire partagé

```bash
sudo mkdir -p /srv/formation-docker/partage
sudo chown 0:2000 /srv/formation-docker/partage
sudo chmod 2770 /srv/formation-docker/partage
```

Le premier chiffre 2 correspond au bit SetGID.

Sur un répertoire, ce mécanisme permet
notamment aux nouveaux fichiers d'hériter
du groupe propriétaire du répertoire.


#### 8.8.4 Ajouter un groupe avec --group-add

Premier conteneur :

```bash
docker run -dit \
    --name application-a \
    --user 1001:1001 \
    --group-add 2000 \
    -v /srv/formation-docker/partage:/data \
    alpine:latest sh
```

Deuxième conteneur :

```bash
docker run -dit \
    --name application-b \
    --user 1002:1002 \
    --group-add 2000 \
    -v /srv/formation-docker/partage:/data \
    alpine:latest sh
```

Vérifions les groupes :

```bash
docker exec application-a id
docker exec application-b id
```

Les deux processus doivent appartenir
au groupe supplémentaire 2000.


#### 8.8.5 Créer un fichier partagé

```bash
docker exec application-a sh -c \
    'umask 0002; echo "Application A" > /data/partage.txt'
```

Vérifions le propriétaire :

```bash
docker exec application-a \
    ls -ln /data/partage.txt
```

Exemple de résultat attendu :

```text
-rw-rw-r-- 1 1001 2000 14 /data/partage.txt
```

Le fichier appartient à l'UID 1001,
mais hérite du GID 2000.

Le umask 0002 permet de conserver
le droit d'écriture du groupe.


#### 8.8.6 Modifier le fichier depuis le second conteneur

```bash
docker exec application-b sh -c \
    'echo "Application B" >> /data/partage.txt'
```

```bash
docker exec application-a \
    cat /data/partage.txt
```

Résultat attendu :

```text
Application A
Application B
```

Les deux applications peuvent accéder
au fichier sans partager le même UID.

!!! note "SetGID et umask"
    Le bit SetGID facilite l'héritage
    du groupe propriétaire.

    Il ne garantit pas automatiquement
    que les nouveaux fichiers seront
    accessibles en écriture au groupe.

    Il faut également vérifier le umask
    et les permissions demandées par
    l'application.



### 8.9 Diagnostiquer les problèmes de permissions

#### 8.9.1 Identifier les erreurs applicatives

La première étape consiste à consulter
les journaux du conteneur.

```bash
docker logs nom-conteneur
```

Pour consulter les dernières lignes :

```bash
docker logs --tail 100 nom-conteneur
```

Exemples d'erreurs :

```text
Permission denied
EACCES
Read-only file system
EROFS
Operation not permitted
EPERM
```


#### 8.9.2 Identifier l'utilisateur configuré

```bash
docker inspect nom-conteneur \
    --format '{{.Config.User}}'
```

Si le conteneur est actif :

```bash
docker exec nom-conteneur id
```

Attention : une application peut changer
d'utilisateur après son démarrage.

L'identité retournée par docker exec id
n'est donc pas nécessairement celle de
tous les processus applicatifs.

Pour observer les processus :

```bash
docker top nom-conteneur
```


#### 8.9.3 Identifier les montages

```bash
docker inspect nom-conteneur \
    --format '{{json .Mounts}}' | jq .
```

Exemple de résultat :

```json
[
    {
        "Type": "bind",
        "Source": "/srv/application/data",
        "Destination": "/data",
        "Mode": "rw",
        "RW": true,
        "Propagation": "rprivate"
    }
]
```

Les principaux champs à vérifier sont :

| Champ | Objectif |
|---|---|
| Type | Identifier le mécanisme de stockage. |
| Source | Identifier la source des données. |
| Destination | Identifier le chemin dans le conteneur. |
| RW | Vérifier si le montage autorise l'écriture. |


#### 8.9.4 Vérifier les permissions depuis le conteneur

```bash
docker exec nom-conteneur ls -ldn /data
```

```bash
docker exec nom-conteneur ls -lan /data
```

```bash
docker exec nom-conteneur stat /data
```

Comparer ensuite :

- L'UID du processus.
- Le GID du processus.
- Les groupes supplémentaires.
- L'UID propriétaire du répertoire.
- Le GID propriétaire du répertoire.
- Les permissions du répertoire.


#### 8.9.5 Vérifier les permissions depuis l'hôte

Dans le cas d'un Bind Mount :

```bash
ls -ldn /srv/application/data
```

```bash
stat /srv/application/data
```

```bash
namei -l /srv/application/data
```

Si des ACL sont utilisées :

```bash
getfacl /srv/application/data
```

La commande getfacl nécessite
généralement le paquet acl.


#### 8.9.6 Vérifier les options de montage

```bash
docker exec nom-conteneur mount
```

Pour vérifier un point de montage précis :

```bash
docker exec nom-conteneur \
    sh -c "mount | grep ' /data '"
```

Il faut notamment vérifier :

- rw : lecture et écriture.
- ro : lecture seule.
- noexec : interdiction d'exécution directe.
- nosuid : restriction des mécanismes SetUID et SetGID.
- nodev : restriction des fichiers de périphériques.


#### 8.9.7 Vérifier le système de fichiers racine

```bash
docker inspect nom-conteneur \
    --format '{{.HostConfig.ReadonlyRootfs}}'
```

Si le résultat est true, le système
de fichiers racine est en lecture seule.

Les montages explicitement configurés
peuvent néanmoins rester accessibles
en écriture.


#### 8.9.8 Vérifier les mécanismes de sécurité

Même lorsque les permissions classiques
semblent correctes, d'autres mécanismes
peuvent interdire une opération.

Exemples :

- AppArmor.
- SELinux.
- Capacités Linux.
- Profils seccomp.
- User namespaces.
- ACL.

Pour consulter les options de sécurité
du moteur Docker :

```bash
docker info --format '{{json .SecurityOptions}}'
```

Pour consulter les événements du noyau :

```bash
sudo journalctl -k | grep -iE 'denied|apparmor|avc|seccomp'
```

Ces mécanismes dépendent de la configuration
du serveur hôte.

Il ne faut pas les désactiver systématiquement
pour résoudre un problème de permissions.


#### 8.9.9 Vérifier la capacité du stockage

Une erreur d'écriture peut également
être liée à une saturation.

```bash
docker exec nom-conteneur df -h /data
```

```bash
docker exec nom-conteneur df -i /data
```

La première commande vérifie l'espace
disponible.

La seconde vérifie les inodes disponibles,
lorsque le système de fichiers expose
cette information.


#### 8.9.10 Méthodologie de diagnostic

```mermaid
flowchart TD
    A["Erreur d'accès aux données"]
    B["Consulter docker logs"]
    C["Identifier le processus et ses UID/GID"]
    D["Identifier le montage"]
    E{"Montage en lecture seule ?"}
    F["Vérifier si RO est intentionnel"]
    G["Vérifier les permissions Linux"]
    H{"Permissions compatibles ?"}
    I["Corriger les droits strictement nécessaires"]
    J["Vérifier ACL et mécanismes de sécurité"]
    K["Vérifier la capacité du stockage"]
    L["Tester de nouveau"]

    A --> B
    B --> C
    C --> D
    D --> E

    E -->|Oui| F
    E -->|Non| G

    G --> H
    H -->|Non| I
    H -->|Oui| J

    F --> L
    I --> L
    J --> K
    K --> L

    classDef diagnostic fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef correction fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,D,G,J,K diagnostic
    class E,H decision
    class F,I,L correction
```


#### 8.9.11 Tableau de diagnostic

| Symptôme | Vérification | Correction possible |
|---|---|---|
| Permission denied | id, ls -ln, stat | Adapter les propriétaires ou permissions. |
| Read-only file system | docker inspect, mount | Vérifier le mode RO ou RW. |
| Operation not permitted | Capacités et journaux du noyau | Adapter les privilèges nécessaires. |
| Fichier invisible | docker inspect, ls | Vérifier les chemins et les montages. |
| Écriture impossible avec UID correct | ACL, groupes, répertoires parents | Identifier la restriction supplémentaire. |
| No space left on device | df -h, df -i | Libérer ou étendre le stockage. |

!!! tip "Méthodologie professionnelle"
    Il faut identifier la cause exacte
    avant de modifier les permissions.

    Une correction doit être ciblée,
    justifiée et vérifiée.



### 8.10 Sécurité et bonnes pratiques

#### 8.10.1 Appliquer le principe du moindre privilège

Une application doit disposer uniquement
des permissions nécessaires à son fonctionnement.

Il est recommandé de :

- Utiliser un utilisateur applicatif dédié.
- Éviter root lorsque cela est possible.
- Limiter les répertoires accessibles en écriture.
- Utiliser des montages en lecture seule.
- Restreindre les groupes supplémentaires.


#### 8.10.2 Éviter chmod 777

La commande suivante attribue tous
les droits à tous les utilisateurs :

```bash
chmod 777 repertoire
```

Cette configuration est généralement
inadaptée aux données applicatives sensibles.

Il est préférable de définir précisément
le propriétaire, le groupe et les permissions.

Exemple pour un répertoire applicatif dédié :

```bash
sudo chown 1000:1000 repertoire
sudo chmod 750 repertoire
```

!!! danger "Mauvaise pratique"
    Ne jamais utiliser chmod -R 777
    comme solution systématique à un
    problème de permissions Docker.

    Cette opération peut exposer des
    données et modifier des permissions
    nécessaires au fonctionnement du système.


#### 8.10.3 Utiliser les montages en lecture seule

Les fichiers de configuration peuvent
souvent être montés en lecture seule.

```bash
--mount type=bind,source=/srv/application/config,target=/config,readonly
```

Cette configuration réduit les risques
de modification accidentelle ou non autorisée.


#### 8.10.4 Limiter les capacités Linux

Lorsque l'application n'a pas besoin
de capacités Linux supplémentaires :

```bash
--cap-drop=ALL
```

Certaines applications nécessitent
cependant des capacités spécifiques.

Elles doivent être ajoutées uniquement
lorsqu'elles sont réellement nécessaires.


#### 8.10.5 Empêcher l'acquisition de nouveaux privilèges

Docker permet d'utiliser l'option :

```bash
--security-opt no-new-privileges=true
```

Cette option empêche notamment
un processus d'acquérir de nouveaux
privilèges lors de l'exécution
d'un programme.


#### 8.10.6 Protéger le socket Docker

Le socket Docker est généralement accessible
depuis le chemin suivant :

```text
/var/run/docker.sock
```

Un accès complet au moteur Docker rootful
permet généralement d'obtenir des privilèges
équivalents à root sur le serveur hôte.

Il faut donc contrôler :

- Les membres du groupe docker.
- Les permissions du socket Docker.
- Les conteneurs ayant accès au socket.
- Les outils d'administration du moteur Docker.

!!! danger "Socket Docker"
    Monter le socket Docker dans un conteneur
    peut lui donner un contrôle important
    sur le moteur et le serveur hôte.

    Un montage du socket en lecture seule
    ne suffit pas à rendre l'API Docker
    accessible uniquement en lecture.


#### 8.10.7 Comprendre rootless et user namespaces

Docker propose des mécanismes permettant
de réduire les risques liés aux privilèges.

| Mécanisme | Principe |
|---|---|
| USER ou --user | Exécuter un processus avec une identité définie. |
| userns-remap | Remapper les UID et GID des conteneurs vers des identifiants de l'hôte. |
| Docker rootless | Exécuter le moteur Docker et les conteneurs sans privilèges root sur l'hôte. |

Ces mécanismes sont complémentaires
et ne répondent pas exactement
aux mêmes besoins.

Leur utilisation peut modifier
la correspondance des UID et GID
pour les stockages montés.


#### 8.10.8 Exemple de conteneur renforcé

```bash
docker run -dit \
    --name application-secure \
    --user 1000:1000 \
    --read-only \
    --cap-drop=ALL \
    --security-opt no-new-privileges=true \
    --memory=256m \
    --mount type=volume,source=vol-permissions,target=/data \
    --tmpfs /tmp:rw,size=32m,mode=1777,noexec,nosuid,nodev \
    alpine:latest sh
```

Cette configuration suppose que
le volume vol-permissions a été
initialisé avec les droits nécessaires
pour l'UID 1000.


#### 8.10.9 Architecture de sécurité

```mermaid
flowchart TD
    A["Conteneur sécurisé"]
    B["Application non-root"]
    C["UID 1000 - GID 1000"]

    D["Système racine RO"]
    E["Volume /data RW"]
    F["tmpfs /tmp RW"]

    G["Capacités supprimées"]
    H["No new privileges"]
    I["Limite mémoire"]

    A --> B
    B --> C

    B --> D
    B --> E
    B --> F

    A --> G
    A --> H
    A --> I

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef security fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A,B,C container
    class D,G,H,I security
    class E storage
    class F memory
```

Cette configuration constitue un exemple
pédagogique de renforcement de la sécurité.

Elle doit être adaptée aux contraintes
de chaque application.


#### 8.10.10 Checklist de mise en production

| Vérification | Objectif |
|---|---|
| Utilisateur applicatif dédié | Limiter les privilèges. |
| UID et GID identifiés | Garantir la cohérence des accès. |
| Permissions des volumes vérifiées | Éviter les erreurs applicatives. |
| Permissions des Bind Mounts vérifiées | Contrôler les accès aux fichiers de l'hôte. |
| Montages RO lorsque possible | Protéger les configurations. |
| Capacités limitées | Réduire les privilèges du processus. |
| Socket Docker protégé | Protéger le moteur Docker. |
| ACL vérifiées si utilisées | Identifier les droits supplémentaires. |
| Journaux disponibles | Faciliter le diagnostic. |
| Configuration documentée | Faciliter la maintenance et l'automatisation. |



### 8.11 Commandes à retenir

| Commande | Description |
|---|---|
| id | Identifier un utilisateur et ses groupes. |
| id -u | Afficher l'UID. |
| id -g | Afficher le GID principal. |
| id -G | Afficher les groupes. |
| ls -l | Afficher les permissions. |
| ls -ln | Afficher les propriétaires numériques. |
| ls -ldn | Inspecter les permissions d'un répertoire. |
| stat | Afficher les informations détaillées d'un fichier. |
| chmod | Modifier les permissions. |
| chown | Modifier le propriétaire. |
| chgrp | Modifier le groupe propriétaire. |
| umask | Consulter ou définir le masque de création. |
| namei -l | Vérifier les permissions des composants d'un chemin. |
| getfacl | Consulter les ACL. |
| docker run --user | Définir l'utilisateur du conteneur. |
| docker run --group-add | Ajouter un groupe supplémentaire. |
| docker exec --user | Définir l'utilisateur d'une commande. |
| docker inspect | Inspecter la configuration Docker. |
| docker top | Observer les processus du conteneur. |
| docker logs | Consulter les journaux applicatifs. |
| mount | Consulter les montages. |
| df -h | Vérifier la capacité du stockage. |
| df -i | Vérifier les inodes disponibles. |
| journalctl -k | Consulter les événements du noyau. |



### 8.12 Conclusion

La gestion des permissions constitue
un élément essentiel de l'administration
des conteneurs Docker.

Cette section nous a permis d'étudier :

- Le fonctionnement des UID et GID.
- Les permissions Linux.
- Les propriétaires des fichiers.
- Les permissions des volumes Docker.
- Les permissions des Bind Mounts.
- Les utilisateurs non-root.
- L'instruction USER dans un Dockerfile.
- Les instructions COPY --chown et COPY --chmod.
- Les groupes supplémentaires.
- Le bit SetGID et le umask.
- Les mécanismes de restriction des privilèges.
- Le diagnostic des erreurs de permissions.
- Les bonnes pratiques en production.


#### Synthèse générale

```mermaid
flowchart TD
    A["Accès aux données Docker"]

    B["Identité du processus"]
    C["Permissions du stockage"]
    D["Options de montage"]
    E["Sécurité du noyau"]

    F["UID et GID"]
    G["Propriétaire et groupe"]
    H["RW ou RO"]
    I["Capacités et profils de sécurité"]

    J["Accès autorisé si toutes les conditions sont satisfaites"]

    A --> B
    A --> C
    A --> D
    A --> E

    B --> F
    C --> G
    D --> H
    E --> I

    F --> J
    G --> J
    H --> J
    I --> J

    classDef docker fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef permission fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534

    class A docker
    class B,C,D,E,F,G,H,I permission
    class J success
```

!!! success "À retenir"
    Une bonne gestion des permissions Docker
    repose sur la cohérence entre l'identité
    des processus, les propriétaires des
    fichiers, les permissions Linux et
    les options de montage.

    L'objectif n'est pas d'accorder
    tous les droits à une application,
    mais de lui attribuer uniquement
    les droits nécessaires à son fonctionnement.





## 9. Partage de données entre plusieurs conteneurs

Dans une architecture conteneurisée, plusieurs
conteneurs peuvent avoir besoin d'accéder aux
mêmes données.

Docker permet de partager des fichiers et des
répertoires entre plusieurs conteneurs grâce
aux volumes et aux Bind Mounts.

Cette approche permet de séparer les responsabilités
des applications tout en leur donnant accès
à un espace de stockage commun.


### 9.1 Principe du partage de données

#### 9.1.1 Isolation par défaut

Par défaut, chaque conteneur possède sa propre
couche d'écriture.

Les fichiers créés dans cette couche ne sont
pas automatiquement accessibles depuis
les autres conteneurs.

```mermaid
flowchart TD
    subgraph C1["Conteneur 1"]
        A["Application A"]
        B["Couche d'écriture 1"]
        A --> B
    end

    subgraph C2["Conteneur 2"]
        C["Application B"]
        D["Couche d'écriture 2"]
        C --> D
    end

    E["Image Docker commune"]

    B --> E
    D --> E

    B -.->|Pas de partage automatique| D

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef writable fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,C,E container
    class B,D writable
```

Même lorsque deux conteneurs utilisent la même
image Docker, leurs couches d'écriture restent
indépendantes.


#### 9.1.2 Utiliser un stockage commun

Pour partager des données, plusieurs conteneurs
peuvent monter une même source de stockage.

```mermaid
flowchart TD
    A["Conteneur 1"]
    B["Conteneur 2"]
    C["Conteneur 3"]

    D["/data"]
    E["/data"]
    F["/shared"]

    G["Volume Docker partagé"]
    H["Système de fichiers du serveur"]

    A --> D
    B --> E
    C --> F

    D <--> G
    E <--> G
    F <--> G

    G --> H

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,D,E,F container
    class G,H storage
```

Les conteneurs accèdent aux mêmes fichiers
à travers leurs points de montage respectifs.

Le chemin de destination peut être différent
dans chaque conteneur.


#### 9.1.3 Partage de stockage et communication réseau

Le partage de données et la communication
réseau sont deux mécanismes différents.

| Mécanisme | Objectif |
|---|---|
| Réseau Docker | Échanger des requêtes et des messages. |
| Volume Docker | Accéder à des données communes. |
| Bind Mount | Accéder à des fichiers communs du serveur hôte. |

Deux conteneurs peuvent partager un volume
sans appartenir au même réseau Docker.

Inversement, deux conteneurs appartenant au
même réseau ne partagent pas automatiquement
leurs fichiers.

!!! success "À retenir"
    L'isolation réseau et l'isolation du
    stockage sont deux mécanismes indépendants.



### 9.2 Architecture avec un volume partagé

#### 9.2.1 Créer un volume commun

```bash
docker volume create vol-partage
```

Vérifions sa création :

```bash
docker volume ls
```

```bash
docker volume inspect vol-partage
```


#### 9.2.2 Créer plusieurs conteneurs

Premier conteneur :

```bash
docker run -dit \
    --name partage-01 \
    --mount type=volume,source=vol-partage,target=/data \
    alpine:latest sh
```

Deuxième conteneur :

```bash
docker run -dit \
    --name partage-02 \
    --mount type=volume,source=vol-partage,target=/data \
    alpine:latest sh
```

Troisième conteneur :

```bash
docker run -dit \
    --name partage-03 \
    --mount type=volume,source=vol-partage,target=/shared \
    alpine:latest sh
```

| Conteneur | Volume | Destination |
|---|---|---|
| partage-01 | vol-partage | /data |
| partage-02 | vol-partage | /data |
| partage-03 | vol-partage | /shared |

Les trois conteneurs utilisent la même source
de stockage malgré des chemins de destination
potentiellement différents.


#### 9.2.3 Créer un fichier depuis le premier conteneur

```bash
docker exec partage-01 sh -c \
    'echo "Formation Docker" > /data/formation.txt'
```

Depuis le deuxième conteneur :

```bash
docker exec partage-02 cat /data/formation.txt
```

Depuis le troisième conteneur :

```bash
docker exec partage-03 cat /shared/formation.txt
```

Résultat attendu :

```text
Formation Docker
```

Il ne s'agit pas de trois copies indépendantes
du fichier.

Les trois conteneurs accèdent au même fichier
stocké dans le volume.


#### 9.2.4 Modifier les données partagées

Depuis le deuxième conteneur :

```bash
docker exec partage-02 sh -c \
    'echo "Modification depuis partage-02" >> /data/formation.txt'
```

Depuis le troisième conteneur :

```bash
docker exec partage-03 cat /shared/formation.txt
```

Résultat attendu :

```text
Formation Docker
Modification depuis partage-02
```

Les modifications sont visibles depuis
les autres conteneurs utilisant le volume,
sous réserve du comportement des applications
et de leurs éventuels caches.


#### 9.2.5 Identifier les conteneurs utilisant un volume

```bash
docker ps -a --filter volume=vol-partage
```

Cette commande permet d'identifier les
conteneurs actifs et arrêtés qui référencent
le volume.

Pour inspecter leurs montages :

```bash
docker inspect partage-01 partage-02 partage-03 \
    --format '{{.Name}} {{json .Mounts}}'
```

Les champs Source et Name permettent
d'identifier le stockage commun.


#### 9.2.6 Observer les données depuis le serveur hôte

Dans notre environnement de formation,
Docker utilise un volume logique LVM
de 40 Go monté sur /var/lib/docker.

Pour identifier le chemin du volume :

```bash
docker volume inspect vol-partage \
    --format '{{.Mountpoint}}'
```

Chemin attendu :

```text
/var/lib/docker/volumes/vol-partage/_data
```

Pour observer les fichiers :

```bash
sudo ls -lah /var/lib/docker/volumes/vol-partage/_data/
```

Cette inspection est réalisée uniquement
à des fins pédagogiques.

La manipulation des données doit de préférence
être effectuée à travers les conteneurs.


#### 9.2.7 Vérifier que les fichiers ne sont pas dupliqués

Dans le premier conteneur :

```bash
docker exec partage-01 \
    stat -c 'Inode=%i Taille=%s' /data/formation.txt
```

Dans le deuxième conteneur :

```bash
docker exec partage-02 \
    stat -c 'Inode=%i Taille=%s' /data/formation.txt
```

Dans le troisième conteneur :

```bash
docker exec partage-03 \
    stat -c 'Inode=%i Taille=%s' /shared/formation.txt
```

Pour un volume local standard, les numéros
d'inode et les tailles doivent correspondre
si les commandes observent le même fichier
et qu'aucune modification n'intervient.

Un inode représente une structure utilisée
par le système de fichiers pour identifier
un fichier et ses métadonnées.

!!! note "Identification d'un fichier"
    Un numéro d'inode est unique à l'intérieur
    d'un système de fichiers, mais pas
    nécessairement sur l'ensemble du serveur.

    Il faut également tenir compte du système
    de fichiers concerné.



### 9.3 Séparation des accès en lecture et en écriture

Toutes les applications utilisant un stockage
partagé n'ont pas nécessairement besoin
de modifier les données.


#### 9.3.1 Principe du producteur et du consommateur

Une architecture peut comporter :

- Un producteur qui génère les données.
- Un ou plusieurs consommateurs qui lisent les données.
- Un stockage partagé.

```mermaid
flowchart TD
    A["Producteur"]
    B["Consommateur 1"]
    C["Consommateur 2"]

    D["Volume partagé"]

    A -->|Lecture et écriture| D
    D -->|Lecture seule| B
    D -->|Lecture seule| C

    classDef producer fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef consumer fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A producer
    class B,C consumer
    class D storage
```


#### 9.3.2 Créer un conteneur producteur

```bash
docker volume create vol-production
```

```bash
docker run -dit \
    --name producteur \
    --mount type=volume,source=vol-production,target=/data \
    alpine:latest sh
```


#### 9.3.3 Créer des conteneurs consommateurs

```bash
docker run -dit \
    --name consommateur-01 \
    --mount type=volume,source=vol-production,target=/data,readonly \
    alpine:latest sh
```

```bash
docker run -dit \
    --name consommateur-02 \
    --mount type=volume,source=vol-production,target=/data,readonly \
    alpine:latest sh
```

| Conteneur | Mode | Responsabilité |
|---|---|---|
| producteur | RW | Générer et modifier les données. |
| consommateur-01 | RO | Consulter les données. |
| consommateur-02 | RO | Consulter les données. |


#### 9.3.4 Générer des données

```bash
docker exec producteur sh -c \
    'echo "Rapport Infrastructure" > /data/rapport.txt'
```

Depuis les consommateurs :

```bash
docker exec consommateur-01 cat /data/rapport.txt
```

```bash
docker exec consommateur-02 cat /data/rapport.txt
```

Résultat attendu :

```text
Rapport Infrastructure
```


#### 9.3.5 Vérifier les restrictions d'écriture

```bash
docker exec consommateur-01 \
    touch /data/test.txt
```

Résultat attendu :

```text
touch: /data/test.txt: Read-only file system
```

Le consommateur peut lire les données
mais ne peut pas les modifier à travers
son montage.


#### 9.3.6 Vérifier la configuration Docker

```bash
docker inspect producteur \
    --format '{{json .Mounts}}' | jq .
```

Le champ RW doit être égal à true.

```bash
docker inspect consommateur-01 \
    --format '{{json .Mounts}}' | jq .
```

Le champ RW doit être égal à false.


#### 9.3.7 Comprendre la portée du mode lecture seule

Le mode lecture seule s'applique au montage
du conteneur concerné.

Il ne rend pas le volume globalement immuable.

Le producteur peut continuer à modifier
les fichiers et les consommateurs peuvent
observer ces modifications.

!!! success "Bonne pratique"
    Lorsqu'un conteneur doit uniquement
    consulter des données, il est recommandé
    de monter le stockage en lecture seule.



### 9.4 Partage de données avec les Bind Mounts

Les Bind Mounts permettent également
de partager un même répertoire du serveur
hôte entre plusieurs conteneurs.


#### 9.4.1 Architecture

```mermaid
flowchart TD
    A["Serveur hôte"]
    B["/srv/formation-docker/shared"]

    C["Conteneur 1 - /data"]
    D["Conteneur 2 - /shared"]
    E["Conteneur 3 - /documents"]

    A --> B

    C <-->|Bind Mount RW| B
    D <-->|Bind Mount RW| B
    B -->|Bind Mount RO| E

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef readonly fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,C,D host
    class B storage
    class E readonly
```


#### 9.4.2 Préparer le répertoire partagé

```bash
sudo mkdir -p /srv/formation-docker/shared
```

```bash
sudo chown "$(id -u):$(id -g)" \
    /srv/formation-docker/shared
```

```bash
chmod 750 /srv/formation-docker/shared
```

Créons un fichier depuis le serveur hôte :

```bash
echo "Fichier cree depuis le serveur" \
    > /srv/formation-docker/shared/formation.txt
```


#### 9.4.3 Monter le répertoire dans plusieurs conteneurs

```bash
docker run -dit \
    --name partage-bind01 \
    --user "$(id -u):$(id -g)" \
    --mount type=bind,source=/srv/formation-docker/shared,target=/data \
    alpine:latest sh
```

```bash
docker run -dit \
    --name partage-bind02 \
    --user "$(id -u):$(id -g)" \
    --mount type=bind,source=/srv/formation-docker/shared,target=/shared,readonly \
    alpine:latest sh
```


#### 9.4.4 Vérifier les données

```bash
docker exec partage-bind01 cat /data/formation.txt
```

```bash
docker exec partage-bind02 cat /shared/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur
```


#### 9.4.5 Modifier les données depuis le conteneur

```bash
docker exec partage-bind01 sh -c \
    'echo "Modification depuis Docker" >> /data/formation.txt'
```

Depuis le serveur hôte :

```bash
cat /srv/formation-docker/shared/formation.txt
```

Résultat attendu :

```text
Fichier cree depuis le serveur
Modification depuis Docker
```

Le serveur hôte et les conteneurs accèdent
aux mêmes fichiers.


#### 9.4.6 Comparaison entre volume et Bind Mount

| Critère | Volume Docker | Bind Mount |
|---|---|---|
| Gestion du stockage | Docker | Administrateur |
| Partage entre conteneurs | Oui | Oui |
| Accès direct depuis l'hôte | Déconseillé pour les modifications | Oui |
| Chemin source | Géré par Docker | Défini explicitement |
| Dépendance au chemin de l'hôte | Faible avec un volume standard | Forte |
| Lecture seule | Oui | Oui |
| Cas fréquent | Données applicatives | Configuration et fichiers de travail |



### 9.5 Architecture applicative avec Nginx

Nous allons étudier une architecture
dans laquelle un conteneur génère des
fichiers HTML et un autre conteneur
les publie à travers un serveur web Nginx.

Cette architecture permet de séparer
la génération du contenu de sa publication.


#### 9.5.1 Présentation de l'architecture

```mermaid
flowchart LR
    A["Administrateur / Automatisation"]

    B["Conteneur générateur Alpine"]
    C["Volume vol-web"]
    D["Conteneur Nginx"]
    E["Client HTTP"]

    A --> B
    B -->|Écriture HTML| C
    C -->|Lecture seule| D
    E <-->|HTTP port 8085| D

    classDef generator fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef web fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B generator
    class C storage
    class D,E web
```

| Composant | Responsabilité |
|---|---|
| Alpine | Générer les fichiers HTML. |
| Volume Docker | Conserver les fichiers. |
| Nginx | Publier les fichiers via HTTP. |
| Client | Consulter les pages web. |


#### 9.5.2 Créer le volume web

```bash
docker volume create vol-web
```


#### 9.5.3 Créer le conteneur générateur

```bash
docker run -dit \
    --name generateur-web \
    --mount type=volume,source=vol-web,target=/data \
    alpine:latest sh
```


#### 9.5.4 Générer une page HTML

```bash
docker exec -i generateur-web \
    sh -c 'cat > /data/index.html' <<'EOF'
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>NdiayeTecSolutions</title>
</head>
<body>
    <h1>Formation Docker</h1>
    <h2>Chapitre 05 - Stockage Docker</h2>
    <p>Cette page est generee depuis un conteneur Alpine.</p>
    <p>Elle est publiee par un conteneur Nginx.</p>
</body>
</html>
EOF
```

Vérifions le fichier :

```bash
docker exec generateur-web ls -lh /data/
```


#### 9.5.5 Créer le serveur Nginx

```bash
docker run -d \
    --name nginx-partage \
    -p 8085:80 \
    --mount type=volume,source=vol-web,target=/usr/share/nginx/html,readonly \
    nginx:alpine
```

| Paramètre | Description |
|---|---|
| -p 8085:80 | Publication du port HTTP. |
| source=vol-web | Volume contenant les fichiers HTML. |
| target=/usr/share/nginx/html | Répertoire web de Nginx. |
| readonly | Montage en lecture seule. |

Le port 8085 doit être disponible sur
le serveur hôte.

Pour limiter l'accès au serveur hôte
uniquement, il est possible d'utiliser
la publication suivante :

```bash
-p 127.0.0.1:8085:80
```


#### 9.5.6 Tester le serveur web

Depuis le serveur hôte :

```bash
curl -I http://localhost:8085
```

Résultat attendu simplifié :

```text
HTTP/1.1 200 OK
Server: nginx
Content-Type: text/html
```

Pour récupérer le contenu de la page :

```bash
curl http://localhost:8085
```

Depuis un navigateur distant, si la publication
du port et le pare-feu l'autorisent :

```text
http://IP_DU_SERVEUR:8085
```


#### 9.5.7 Modifier la page sans reconstruire l'image

```bash
docker exec generateur-web sh -c \
    'echo "<h1>Nouvelle version de la formation Docker</h1>" > /data/index.html'
```

Vérifions le contenu publié :

```bash
curl http://localhost:8085
```

Résultat attendu :

```html
<h1>Nouvelle version de la formation Docker</h1>
```

Dans cette configuration standard de Nginx,
il n'est pas nécessaire de reconstruire
l'image ou de redémarrer le conteneur
pour publier le nouveau fichier.

Un éventuel cache HTTP ou applicatif
peut toutefois modifier ce comportement.


#### 9.5.8 Vérifier les restrictions de Nginx

```bash
docker exec nginx-partage \
    touch /usr/share/nginx/html/test.txt
```

Résultat attendu :

```text
touch: /usr/share/nginx/html/test.txt: Read-only file system
```

Le serveur web peut publier les fichiers,
mais son montage ne lui permet pas
de les modifier.


#### 9.5.9 Vérifier la persistance du contenu

Supprimons uniquement le conteneur Nginx :

```bash
docker rm -f nginx-partage
```

Vérifions que le volume existe toujours :

```bash
docker volume ls
```

Recréons le serveur web :

```bash
docker run -d \
    --name nginx-partage \
    -p 8085:80 \
    --mount type=volume,source=vol-web,target=/usr/share/nginx/html,readonly \
    nginx:alpine
```

```bash
curl http://localhost:8085
```

Le contenu publié doit être conservé
malgré le remplacement du conteneur.


#### 9.5.10 Synthèse de l'architecture

```mermaid
flowchart TD
    A["Conteneur générateur"]
    B["/data/index.html"]

    C["Volume vol-web"]
    D["index.html"]

    E["Conteneur Nginx"]
    F["/usr/share/nginx/html/index.html"]

    G["Client HTTP"]
    H["Page HTML"]

    A --> B
    B -->|RW| C
    C --> D

    D -->|RO| F
    F --> E

    G -->|Requête HTTP| E
    E -->|Réponse HTTP| H
    H --> G

    classDef generator fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef web fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B generator
    class C,D storage
    class E,F,G,H web
```

!!! success "À retenir"
    Cette architecture permet de séparer
    la génération des données, leur
    conservation et leur publication.

    Chaque conteneur possède une responsabilité
    spécifique.



### 9.6 Accès simultanés et problèmes de concurrence

Le partage d'un volume entre plusieurs
conteneurs ne garantit pas automatiquement
la cohérence des données.

Lorsque plusieurs processus modifient
simultanément les mêmes fichiers,
des problèmes de concurrence peuvent apparaître.


#### 9.6.1 Comprendre une condition de concurrence

Une condition de concurrence, ou Race Condition,
se produit lorsque le résultat d'une opération
dépend de l'ordre d'exécution de plusieurs
processus.

Exemple :

Deux applications doivent incrémenter
un compteur partagé dont la valeur initiale
est égale à 10.

| Étape | Application A | Application B | Valeur stockée |
|---|---|---|---:|
| 1 | Lecture de 10 | | 10 |
| 2 | | Lecture de 10 | 10 |
| 3 | Calcul de 11 | | 10 |
| 4 | | Calcul de 11 | 10 |
| 5 | Écriture de 11 | | 11 |
| 6 | | Écriture de 11 | 11 |

La valeur finale est 11 alors que
la valeur attendue est 12.

Une mise à jour a été perdue.


#### 9.6.2 Architecture du problème

```mermaid
sequenceDiagram
    participant A as Conteneur A
    participant V as Volume partagé
    participant B as Conteneur B

    Note over V: Compteur = 10

    A->>V: Lire le compteur
    V-->>A: 10

    B->>V: Lire le compteur
    V-->>B: 10

    A->>A: Calculer 10 + 1
    B->>B: Calculer 10 + 1

    A->>V: Écrire 11
    B->>V: Écrire 11

    Note over V: Résultat final = 11 au lieu de 12
```

Le problème ne provient pas directement
du volume Docker.

Il provient de l'absence de coordination
entre les processus qui utilisent les données.


#### 9.6.3 Les principaux risques

| Risque | Description |
|---|---|
| Race Condition | Résultat dépendant de l'ordre d'exécution. |
| Lost Update | Perte d'une modification. |
| Corruption | Données incohérentes ou inutilisables. |
| Lecture partielle | Lecture pendant une écriture incomplète. |
| Écrasement | Remplacement involontaire des données. |
| Deadlock | Blocage entre plusieurs opérations attendant des ressources. |


#### 9.6.4 Démonstration avec un compteur partagé

Créons un volume dédié :

```bash
docker volume create vol-compteur
```

Initialisons le compteur :

```bash
docker run --rm \
    -v vol-compteur:/data \
    alpine:latest \
    sh -c 'echo 0 > /data/compteur.txt'
```

Créons deux conteneurs :

```bash
docker run -dit \
    --name compteur-a \
    -v vol-compteur:/data \
    alpine:latest sh
```

```bash
docker run -dit \
    --name compteur-b \
    -v vol-compteur:/data \
    alpine:latest sh
```

Lançons deux opérations concurrentes
depuis le serveur hôte :

```bash
docker exec compteur-a sh -c '
    valeur=$(cat /data/compteur.txt)
    sleep 3
    echo $((valeur + 1)) > /data/compteur.txt
' &

docker exec compteur-b sh -c '
    valeur=$(cat /data/compteur.txt)
    sleep 3
    echo $((valeur + 1)) > /data/compteur.txt
' &

wait
```

Vérifions le résultat :

```bash
docker exec compteur-a cat /data/compteur.txt
```

Résultat possible :

```text
1
```

Les deux processus peuvent avoir lu
la valeur 0 avant d'effectuer leur
écriture respective.

Le résultat dépend de leur ordre
réel d'exécution.


#### 9.6.5 Utiliser un verrou de fichier

Linux fournit des mécanismes de verrouillage
permettant de coordonner certains accès
concurrents.

La commande flock permet d'utiliser
un verrou de fichier.

Dans nos conteneurs Alpine de démonstration,
installons l'utilitaire si nécessaire :

```bash
docker exec compteur-a apk add --no-cache flock
docker exec compteur-b apk add --no-cache flock
```

Vérifions sa disponibilité :

```bash
docker exec compteur-a which flock
docker exec compteur-b which flock
```

Réinitialisons le compteur lorsque
les opérations précédentes sont terminées :

```bash
docker exec compteur-a sh -c \
    'echo 0 > /data/compteur.txt'
```


#### 9.6.6 Protéger les opérations concurrentes

```bash
docker exec compteur-a flock -x /data/compteur.lock sh -c '
    valeur=$(cat /data/compteur.txt)
    sleep 3
    echo $((valeur + 1)) > /data/compteur.txt
' &

docker exec compteur-b flock -x /data/compteur.lock sh -c '
    valeur=$(cat /data/compteur.txt)
    sleep 3
    echo $((valeur + 1)) > /data/compteur.txt
' &

wait
```

Vérifions le compteur :

```bash
docker exec compteur-a cat /data/compteur.txt
```

Résultat attendu :

```text
2
```

Le verrou exclusif empêche les deux
processus coopérants d'exécuter
simultanément la section critique.


#### 9.6.7 Fonctionnement du verrou

```mermaid
sequenceDiagram
    participant A as Conteneur A
    participant V as Volume partagé
    participant B as Conteneur B

    Note over V: Compteur = 0

    A->>V: Acquérir le verrou
    V-->>A: Verrou accordé

    B->>V: Demander le verrou
    Note over B: Attente

    A->>V: Lire 0
    A->>V: Écrire 1
    A->>V: Libérer le verrou

    V-->>B: Verrou accordé

    B->>V: Lire 1
    B->>V: Écrire 2
    B->>V: Libérer le verrou

    Note over V: Compteur = 2
```

!!! warning "Limites du verrouillage"
    Le verrouillage avec flock est généralement
    coopératif.

    Tous les processus concernés doivent
    respecter le même mécanisme de verrouillage.

    Il faut également vérifier la prise en
    charge des verrous par le système de fichiers,
    notamment avec les stockages réseau.

    Le fichier de verrouillage ne doit pas
    être supprimé ou remplacé pendant son utilisation.


#### 9.6.8 Utiliser un remplacement atomique

Une application peut éviter d'exposer
un fichier partiellement écrit en générant
d'abord un fichier temporaire.

Une fois l'écriture terminée, elle remplace
le fichier final.

```bash
docker exec producteur sh -c '
    fichier=$(mktemp /data/.rapport.XXXXXX)
    printf "Nouveau rapport Infrastructure\n" > "$fichier" &&
    chmod 644 "$fichier" &&
    mv -f "$fichier" /data/rapport.txt
'
```

```mermaid
flowchart LR
    A["Générer le fichier temporaire"]
    B["Terminer les écritures"]
    C["Renommer vers rapport.txt"]
    D["Fichier final disponible"]

    A --> B
    B --> C
    C --> D

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C process
    class D success
```

Le renommage est atomique lorsqu'il est
effectué dans le même système de fichiers
et que celui-ci prend en charge cette
sémantique.

Un lecteur ouvrant le chemin final voit
alors l'ancienne ou la nouvelle version,
plutôt qu'un fichier en cours de génération.

Cette méthode ne résout pas à elle seule
les mises à jour concurrentes.

Elle ne garantit pas non plus la durabilité
des données après une panne électrique.
Des mécanismes supplémentaires, tels que
fsync, peuvent être nécessaires.


#### 9.6.9 Utiliser des mécanismes applicatifs adaptés

Dans une architecture professionnelle,
la coordination peut être assurée par :

- Des transactions de base de données.
- Des verrous applicatifs.
- Des files de messages.
- Un producteur unique.
- Des mécanismes de synchronisation distribués.
- Des API dédiées.

| Mécanisme | Cas d'utilisation |
|---|---|
| flock | Coordination simple sur un système de fichiers compatible. |
| Transactions SQL | Modifications concurrentes de données structurées. |
| File de messages | Distribution de tâches entre plusieurs workers. |
| Producteur unique | Génération centralisée de fichiers. |
| Remplacement atomique | Publication de fichiers complets. |

!!! success "À retenir"
    Docker fournit le mécanisme de partage
    du stockage.

    La cohérence des données reste principalement
    sous la responsabilité des applications.



### 9.7 Partage de données entre plusieurs serveurs Docker

Jusqu'à présent, les volumes utilisés
étaient hébergés sur un seul serveur Docker.


#### 9.7.1 Limite des volumes locaux

Un volume utilisant le pilote local
standard est généralement associé
au serveur Docker sur lequel il a été créé.

```mermaid
flowchart TD
    subgraph HOST1["Serveur Docker 01"]
        A["Conteneur A"]
        B["Volume vol-data"]
        A --> B
    end

    subgraph HOST2["Serveur Docker 02"]
        C["Conteneur B"]
        D["Volume vol-data"]
        C --> D
    end

    B -.->|Pas de synchronisation automatique| D

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C container
    class B,D storage
```

Deux volumes portant le même nom
sur deux serveurs Docker différents
ne correspondent pas automatiquement
au même stockage.


#### 9.7.2 Utiliser un stockage réseau

Pour partager des fichiers entre plusieurs
serveurs, il est possible d'utiliser
un stockage réseau compatible.

Exemples :

- NFS.
- SMB/CIFS.
- Systèmes de fichiers distribués.
- Solutions de stockage fournissant des pilotes Docker.

```mermaid
flowchart TD
    A["Serveur Docker 01"]
    B["Serveur Docker 02"]
    C["Serveur Docker 03"]

    D["Conteneur A"]
    E["Conteneur B"]
    F["Conteneur C"]

    G["Réseau de stockage"]
    H["Serveur NFS / NAS"]
    I["Système de fichiers partagé"]

    A --> D
    B --> E
    C --> F

    D --> G
    E --> G
    F --> G

    G --> H
    H --> I

    classDef host fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef network fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,D,E,F host
    class G network
    class H,I storage
```


#### 9.7.3 Exemple d'architecture NFS

| Composant | Valeur d'exemple |
|---|---|
| Serveur NFS | 192.168.56.100 |
| Export NFS | /exports/docker |
| Serveur Docker 01 | 192.168.56.101 |
| Serveur Docker 02 | 192.168.56.102 |
| Protocole | NFSv4 |
| Volume Docker | vol-nfs |

Les adresses IP présentées constituent
un exemple d'architecture.

Un serveur NFS fonctionnel et correctement
configuré est nécessaire avant d'utiliser
les commandes suivantes.


#### 9.7.4 Créer un volume Docker utilisant NFS

```bash
docker volume create \
    --driver local \
    --opt type=nfs \
    --opt o=addr=192.168.56.100,rw,nfsvers=4 \
    --opt device=:/exports/docker \
    vol-nfs
```

| Option | Description |
|---|---|
| --driver local | Utilise le pilote local Docker. |
| type=nfs | Définit le type de système de fichiers. |
| addr | Adresse du serveur NFS. |
| rw | Demande un accès en lecture et écriture. |
| nfsvers=4 | Utilise NFS version 4. |
| device | Définit le chemin de l'export NFS. |

Le chemin doit correspondre à celui
effectivement exporté par le serveur NFS.

Le noyau du serveur Docker doit prendre
en charge le montage NFS.


#### 9.7.5 Inspecter le volume NFS

```bash
docker volume inspect vol-nfs
```

Exemple de configuration attendue :

```json
{
    "Driver": "local",
    "Name": "vol-nfs",
    "Options": {
        "device": ":/exports/docker",
        "o": "addr=192.168.56.100,rw,nfsvers=4",
        "type": "nfs"
    },
    "Scope": "local"
}
```

Le champ Scope reste local car le volume
est géré par le moteur Docker local.

Cela ne signifie pas que les données
sont physiquement stockées sur le serveur
Docker.


#### 9.7.6 Monter le volume NFS dans un conteneur

```bash
docker run -dit \
    --name application-nfs \
    --mount type=volume,source=vol-nfs,target=/data \
    alpine:latest sh
```

Vérifions le montage :

```bash
docker exec application-nfs mount
```

```bash
docker exec application-nfs df -h /data
```

La création du volume ne garantit pas
à elle seule que le serveur NFS est
accessible.

Le montage effectif intervient lors
de son utilisation par un conteneur.


#### 9.7.7 Partager le stockage entre deux serveurs

Sur le deuxième serveur Docker, il faut
également déclarer un volume pointant
vers le même export NFS.

```bash
docker volume create \
    --driver local \
    --opt type=nfs \
    --opt o=addr=192.168.56.100,rw,nfsvers=4 \
    --opt device=:/exports/docker \
    vol-nfs
```

Les deux moteurs Docker disposent alors
de leur propre définition de volume,
mais utilisent une source de stockage commune.

L'accès effectif dépend des permissions,
des exports NFS et de la disponibilité
du réseau.


#### 9.7.8 Comprendre les permissions NFS

Les permissions NFS dépendent notamment :

- Des UID et GID.
- Des permissions du système de fichiers distant.
- Des règles d'export.
- Du mécanisme d'authentification.
- Du root squashing.

Le root squashing permet notamment
de remapper les accès effectués avec
l'UID 0 vers un utilisateur non privilégié
sur le serveur NFS.

Un conteneur exécuté avec root ne dispose
donc pas nécessairement des droits root
sur le stockage distant.

!!! warning "Sécurité NFS"
    Il ne faut pas désactiver le root squashing
    uniquement pour résoudre un problème
    de permissions.

    Il est préférable de configurer des
    identifiants applicatifs cohérents
    et des permissions adaptées.


#### 9.7.9 Limites du stockage réseau

| Contrainte | Conséquence possible |
|---|---|
| Latence réseau | Augmentation des temps d'accès. |
| Panne réseau | Blocage ou échec des opérations. |
| Indisponibilité du NAS | Données temporairement inaccessibles. |
| Permissions incohérentes | Erreurs d'accès. |
| Verrouillage incompatible | Problèmes de concurrence. |
| Saturation réseau | Dégradation des performances. |

Un stockage partagé n'est pas nécessairement
un stockage hautement disponible.

La haute disponibilité dépend également
de l'architecture du stockage et du réseau.


#### 9.7.10 Comparaison entre stockage local et distant

| Critère | Volume local standard | Volume NFS |
|---|---|---|
| Stockage physique | Serveur Docker | Serveur distant |
| Partage sur un même serveur | Oui | Oui |
| Partage entre plusieurs serveurs | Non automatiquement | Oui |
| Dépendance au réseau de stockage | Non | Oui |
| Latence | Généralement faible | Dépend du réseau et du NAS |
| Permissions | Linux local | Linux et configuration NFS |
| Haute disponibilité | Selon l'infrastructure | Selon l'infrastructure |
| Sauvegarde | Locale ou externalisée | Selon la solution de stockage |



### 9.8 Cas d'utilisation en production

#### 9.8.1 Génération de rapports

Une application peut générer des rapports
PDF, CSV ou HTML.

Une seconde application peut les publier
ou les transmettre aux utilisateurs.

```mermaid
flowchart LR
    A["Collecte des données"]
    B["Générateur de rapports"]
    C["Volume partagé"]
    D["Serveur web"]
    E["Utilisateur"]

    A --> B
    B -->|RW| C
    C -->|RO| D
    D --> E

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,D,E process
    class C storage
```

Exemples :

- Rapports de supervision.
- Rapports de sauvegarde.
- Inventaires d'infrastructure.
- Rapports de consommation.
- Exports de données.


#### 9.8.2 Application Django et Nginx

Dans une architecture Django,
plusieurs mécanismes de stockage
peuvent être utilisés.

```mermaid
flowchart TD
    A["Client HTTP"]
    B["Nginx"]
    C["Django / Gunicorn"]
    D["PostgreSQL"]

    E["Volume static"]
    F["Volume media"]
    G["Volume postgres-data"]

    A --> B
    B -->|Requêtes applicatives| C
    C -->|SQL| D

    C -->|Génération RW| E
    C -->|Fichiers utilisateurs RW| F

    E -->|Lecture seule| B
    F -->|Lecture seule| B

    D <--> G

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef database fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,B,C app
    class E,F,G storage
    class D database
```

| Stockage | Utilisation | Accès |
|---|---|---|
| static | CSS, JavaScript et images statiques | Django RW, Nginx RO |
| media | Fichiers envoyés par les utilisateurs | Django RW, Nginx RO |
| postgres-data | Fichiers internes PostgreSQL | PostgreSQL uniquement |

Dans cette architecture, Django peut
générer les fichiers statiques avec
la commande collectstatic.

Nginx peut ensuite servir ces fichiers
directement aux clients HTTP.

Les fichiers utilisateurs privés ne
doivent pas être exposés publiquement
sans contrôle d'accès approprié.


#### 9.8.3 Traitement de fichiers par des workers

```mermaid
flowchart TD
    A["Application principale"]
    B["File de messages"]
    C["Worker 01"]
    D["Worker 02"]
    E["Worker 03"]

    F["Stockage partagé"]
    G["Résultats des traitements"]

    A --> B
    B --> C
    B --> D
    B --> E

    C --> F
    D --> F
    E --> F

    F --> G

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef queue fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C,D,E app
    class B queue
    class F,G storage
```

Les workers peuvent accéder aux fichiers
communs pour réaliser différents traitements.

La file de messages permet de distribuer
les tâches et de limiter les conflits.

Les applications doivent néanmoins prévoir
la gestion des doublons, des reprises
et des éventuelles exécutions concurrentes.


#### 9.8.4 Collecte de journaux applicatifs

Une application peut écrire des journaux
dans un volume partagé.

Un agent de collecte peut monter ce
volume en lecture seule afin de lire
les fichiers.

```mermaid
flowchart LR
    A["Application"]
    B["Volume de journaux"]
    C["Agent de collecte"]
    D["Plateforme de supervision"]

    A -->|RW| B
    B -->|RO| C
    C --> D

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C,D app
    class B storage
```

Cette architecture peut être utilisée
pour les applications qui doivent
écrire leurs journaux dans des fichiers.

Dans de nombreux environnements Docker,
il est également recommandé d'utiliser
la sortie standard stdout et stderr
avec un mécanisme de collecte adapté.


#### 9.8.5 Attention aux bases de données

Il ne faut pas monter simultanément
le même répertoire de données PostgreSQL
ou MySQL dans plusieurs instances
indépendantes du moteur de base de données.

```mermaid
flowchart TD
    A["Instance PostgreSQL 01"]
    B["Instance PostgreSQL 02"]

    C["Même répertoire de données"]

    A -->|Écriture| C
    B -->|Écriture concurrente| C

    D["Risque de corruption ou de refus de démarrage"]

    C --> D

    classDef database fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,B database
    class C,D danger
```

Les bases de données utilisent leurs
propres mécanismes de gestion des fichiers,
de verrouillage et de cohérence.

Une architecture de haute disponibilité
doit utiliser les mécanismes de réplication
ou de clustering pris en charge par
le moteur de base de données.


#### 9.8.6 Architecture recommandée pour une base de données

```mermaid
flowchart TD
    A["Application 01"]
    B["Application 02"]
    C["Application 03"]

    D["Serveur PostgreSQL"]
    E["Volume postgres-data"]

    A -->|SQL| D
    B -->|SQL| D
    C -->|SQL| D

    D <--> E

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef database fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C app
    class D database
    class E storage
```

Les applications communiquent avec
la base de données à travers le réseau.

Seul le moteur PostgreSQL accède
directement à son répertoire de données.

!!! danger "Bases de données"
    Un volume partagé ne constitue pas
    un mécanisme de réplication de
    base de données.

    Il ne remplace ni les transactions,
    ni les mécanismes de clustering,
    ni les sauvegardes.



### 9.9 Diagnostiquer les problèmes de partage

#### 9.9.1 Identifier les conteneurs concernés

```bash
docker ps -a
```

```bash
docker ps -a --filter volume=vol-partage
```

Vérifier que tous les conteneurs
concernés référencent le stockage attendu.


#### 9.9.2 Comparer les sources des montages

```bash
docker inspect partage-01 partage-02 \
    --format '{{.Name}} {{json .Mounts}}'
```

Comparer notamment :

- Le type de montage.
- Le nom du volume.
- Le chemin source.
- Le chemin de destination.
- Le mode de lecture et d'écriture.


#### 9.9.3 Vérifier les fichiers

```bash
docker exec partage-01 ls -lah /data
```

```bash
docker exec partage-02 ls -lah /data
```

Pour comparer le contenu d'un fichier :

```bash
docker exec partage-01 \
    sha256sum /data/formation.txt
```

```bash
docker exec partage-02 \
    sha256sum /data/formation.txt
```

Les empreintes doivent être identiques
si le contenu est identique et qu'aucune
modification ne survient pendant les lectures.

Une empreinte identique ne prouve pas
à elle seule que les deux conteneurs
utilisent le même stockage.


#### 9.9.4 Vérifier les permissions

```bash
docker exec partage-01 id
docker exec partage-02 id
```

```bash
docker exec partage-01 ls -ldn /data
docker exec partage-02 ls -ldn /data
```

Il faut comparer les UID, GID et
permissions des répertoires partagés.


#### 9.9.5 Vérifier les options de montage

```bash
docker exec partage-01 \
    sh -c "mount | grep ' /data '"
```

```bash
docker exec partage-02 \
    sh -c "mount | grep ' /data '"
```

Un conteneur peut utiliser un montage
RW tandis qu'un autre utilise un
montage RO sur la même source.


#### 9.9.6 Vérifier la capacité du stockage

```bash
docker exec partage-01 df -h /data
```

```bash
docker exec partage-01 df -i /data
```

Pour consulter l'utilisation du stockage Docker :

```bash
docker system df -v
```

Ces commandes permettent d'identifier
certaines situations de saturation.


#### 9.9.7 Vérifier un stockage NFS

Depuis le serveur Docker :

```bash
findmnt -t nfs,nfs4
```

```bash
nfsstat -m
```

La commande nfsstat est généralement
fournie par le paquet nfs-common
sur Debian.

Les montages Docker peuvent également
être visibles dans l'espace de montage
du moteur Docker ou du conteneur.

Pour vérifier depuis le conteneur :

```bash
docker exec application-nfs mount
```

Pour consulter les erreurs du moteur :

```bash
sudo journalctl -u docker --since "30 minutes ago"
```

Pour vérifier les événements du noyau :

```bash
sudo journalctl -k | grep -iE 'nfs|timeout|not responding'
```


#### 9.9.8 Vérifier les erreurs applicatives

```bash
docker logs --tail 100 partage-01
```

```bash
docker logs --tail 100 partage-02
```

Pour le serveur web :

```bash
docker logs --tail 100 nginx-partage
```

Les journaux peuvent permettre d'identifier :

- Une erreur de permission.
- Un fichier absent.
- Un stockage indisponible.
- Une erreur de verrouillage.
- Une erreur de lecture ou d'écriture.


#### 9.9.9 Méthodologie de diagnostic

```mermaid
flowchart TD
    A["Problème de partage de données"]

    B["Identifier les conteneurs"]
    C["Inspecter les montages"]
    D{"Même source de stockage ?"}

    E["Corriger la configuration du montage"]
    F["Vérifier UID, GID et permissions"]

    G{"Accès autorisé ?"}
    H["Corriger les permissions nécessaires"]

    I["Vérifier la capacité et la disponibilité"]
    J["Vérifier les accès concurrents"]
    K["Consulter les journaux"]
    L["Valider le fonctionnement"]

    A --> B
    B --> C
    C --> D

    D -->|Non| E
    D -->|Oui| F

    F --> G
    G -->|Non| H
    G -->|Oui| I

    E --> L
    H --> L

    I --> J
    J --> K
    K --> L

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef correction fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,F,I,J,K process
    class D,G decision
    class E,H,L correction
```


#### 9.9.10 Tableau de diagnostic

| Symptôme | Cause possible | Vérification |
|---|---|---|
| Fichier absent dans un conteneur | Volume ou chemin différent | docker inspect |
| Permission denied | UID ou GID incompatible | id, ls -ln |
| Read-only file system | Montage RO | docker inspect, mount |
| Fichier incomplet | Écriture concurrente | Journaux et logique applicative |
| Modification perdue | Race Condition | Mécanisme de verrouillage |
| Écriture impossible | Stockage saturé | df -h, df -i |
| Volume distant inaccessible | Problème réseau ou NFS | mount, journaux système |
| Ancienne version affichée | Cache applicatif ou HTTP | curl, configuration applicative |



### 9.10 Sécurité et bonnes pratiques

#### 9.10.1 Séparer les responsabilités

Chaque conteneur doit disposer uniquement
des accès nécessaires à son rôle.

| Type de conteneur | Accès recommandé |
|---|---|
| Générateur de données | RW |
| Serveur web statique | RO |
| Agent de collecte | RO si possible |
| Application de traitement | Selon les besoins |
| Base de données | Accès exclusif à ses fichiers internes |


#### 9.10.2 Limiter le nombre de processus écrivains

Lorsque cela est possible, il est préférable
de confier l'écriture des données à
un composant clairement identifié.

```mermaid
flowchart TD
    A["Producteur unique"]
    B["Stockage partagé"]

    C["Lecteur 01"]
    D["Lecteur 02"]
    E["Lecteur 03"]

    A -->|RW| B

    B -->|RO| C
    B -->|RO| D
    B -->|RO| E

    classDef writer fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef reader fill:#fef3c7,stroke:#d97706,color:#92400e

    class A writer
    class B storage
    class C,D,E reader
```

Cette architecture réduit certains
risques de concurrence.


#### 9.10.3 Utiliser des volumes dédiés

Il est recommandé de séparer les données
selon leur fonction.

| Volume | Utilisation |
|---|---|
| vol-database | Données de base de données |
| vol-media | Fichiers utilisateurs |
| vol-static | Fichiers statiques |
| vol-reports | Rapports générés |
| vol-logs | Journaux applicatifs |

Cette séparation facilite :

- La gestion des permissions.
- Les sauvegardes.
- La restauration.
- La supervision.
- La maintenance.
- La gestion du cycle de vie des données.


#### 9.10.4 Ne pas partager inutilement les données sensibles

Les conteneurs ne doivent pas accéder
à des données dont ils n'ont pas besoin.

Il faut notamment protéger :

- Les clés privées.
- Les certificats sensibles.
- Les identifiants de connexion.
- Les fichiers de configuration confidentiels.
- Les données personnelles.
- Les sauvegardes.

Les secrets doivent être gérés avec
des mécanismes adaptés à l'environnement.


#### 9.10.5 Prévoir la concurrence

Lorsque plusieurs applications doivent
modifier les mêmes données, il faut
prévoir un mécanisme de coordination.

Le choix dépend notamment :

- Du type de données.
- Du système de fichiers.
- Du nombre de processus.
- Du nombre de serveurs.
- Des exigences de cohérence.
- Des besoins de disponibilité.


#### 9.10.6 Surveiller le stockage partagé

| Indicateur | Objectif |
|---|---|
| Espace disponible | Prévenir la saturation. |
| Inodes disponibles | Prévenir l'épuisement des entrées. |
| Latence | Identifier les lenteurs. |
| Débit | Observer les performances. |
| Erreurs d'accès | Détecter les problèmes de permissions. |
| Disponibilité réseau | Surveiller les stockages distants. |
| État des sauvegardes | Garantir la possibilité de restauration. |


#### 9.10.7 Documenter les dépendances

Pour chaque stockage partagé, il est
recommandé de documenter :

- Le nom du volume.
- Son emplacement physique.
- Les conteneurs consommateurs.
- Les conteneurs producteurs.
- Les permissions nécessaires.
- Les modes RW et RO.
- La politique de sauvegarde.
- La procédure de restauration.
- Les dépendances réseau.


#### 9.10.8 Prévoir les sauvegardes

Le partage d'un volume ne protège pas
contre la perte de données.

Une suppression effectuée depuis
un conteneur disposant d'un accès RW
peut affecter tous les autres conteneurs.

```mermaid
flowchart TD
    A["Conteneur A"]
    B["Conteneur B"]
    C["Volume partagé"]

    D["Suppression accidentelle"]
    E["Données indisponibles pour tous"]
    F["Sauvegarde indépendante"]
    G["Restauration"]

    A --> C
    B --> C

    A --> D
    D --> C
    C --> E

    F --> G
    G --> C

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,B container
    class C,F,G storage
    class D,E danger
```

!!! warning "Persistance et sauvegarde"
    Un volume persistant n'est pas
    une sauvegarde.

    Une sauvegarde doit permettre de
    récupérer les données après une
    suppression, une corruption ou
    une panne du stockage.



### 9.11 Commandes à retenir

| Commande | Description |
|---|---|
| docker volume create | Créer un volume partagé. |
| docker volume ls | Lister les volumes. |
| docker volume inspect | Inspecter la configuration du volume. |
| docker run -v | Monter un volume ou un Bind Mount. |
| docker run --mount | Déclarer explicitement un montage. |
| docker ps -a --filter volume= | Identifier les conteneurs utilisant un volume. |
| docker inspect | Comparer les sources et destinations. |
| docker exec | Accéder aux données depuis un conteneur. |
| docker logs | Consulter les journaux applicatifs. |
| docker system df -v | Observer l'utilisation du stockage Docker. |
| stat | Consulter les métadonnées d'un fichier. |
| sha256sum | Comparer le contenu de fichiers. |
| flock | Coordonner des accès concurrents. |
| mount | Vérifier les montages. |
| findmnt | Identifier les systèmes de fichiers montés. |
| df -h | Vérifier l'espace disponible. |
| df -i | Vérifier les inodes disponibles. |
| nfsstat -m | Consulter les informations des montages NFS. |
| curl | Tester un service HTTP. |



### 9.12 Conclusion

Cette section nous a permis de comprendre
comment plusieurs conteneurs peuvent
accéder à un stockage commun.

Les principales notions étudiées sont :

- L'isolation des couches d'écriture.
- Le partage des volumes Docker.
- Le partage des Bind Mounts.
- Les points de montage différents.
- La séparation des accès RW et RO.
- Les architectures producteur et consommateur.
- La publication de fichiers avec Nginx.
- Les conditions de concurrence.
- Le verrouillage des fichiers.
- Le remplacement atomique.
- Le partage entre plusieurs serveurs.
- Les volumes utilisant NFS.
- Les architectures applicatives en production.
- Le diagnostic des problèmes de partage.
- La sécurité et les bonnes pratiques.


#### Synthèse générale

```mermaid
flowchart TD
    A["Partage de données Docker"]

    B["Volume Docker"]
    C["Bind Mount"]
    D["Stockage réseau"]

    E["Partage local"]
    F["Fichiers du serveur hôte"]
    G["Partage entre serveurs"]

    H["Permissions et modes RW / RO"]
    I["Gestion de la concurrence"]
    J["Supervision"]
    K["Sauvegarde et restauration"]

    A --> B
    A --> C
    A --> D

    B --> E
    C --> F
    D --> G

    E --> H
    F --> H
    G --> H

    H --> I
    H --> J
    H --> K

    classDef docker fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef security fill:#fef3c7,stroke:#d97706,color:#92400e

    class A docker
    class B,C,D,E,F,G storage
    class H,I,J,K security
```

!!! success "À retenir"
    Docker permet de partager facilement
    des données entre plusieurs conteneurs.

    Cependant, le partage du stockage ne
    garantit pas automatiquement la sécurité,
    la cohérence ou la disponibilité des données.

    Une architecture professionnelle doit
    également prévoir les permissions,
    la coordination des écritures,
    la supervision et les sauvegardes.





## 10. Sauvegarde et restauration des données Docker

### 10.1 Pourquoi sauvegarder les volumes ?

Les volumes Docker permettent de conserver les
données indépendamment du cycle de vie des
conteneurs.

Cependant, ils ne protègent pas contre :

- La suppression accidentelle des données.
- La suppression d'un volume.
- La corruption des fichiers.
- Une panne du disque.
- Une erreur applicative.
- La perte du serveur Docker.

```mermaid
flowchart LR
    A["Conteneur Docker"]
    B["Volume persistant"]
    C["Archive de sauvegarde"]
    D["Stockage distant"]

    A <--> B
    B -->|Sauvegarde| C
    C --> D
    D -.->|Restauration| B

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef backup fill:#fef3c7,stroke:#d97706,color:#92400e

    class A app
    class B storage
    class C,D backup
```

!!! warning "Persistance et sauvegarde"
    Un volume persistant n'est pas une sauvegarde.
    Il est nécessaire de conserver une copie
    indépendante des données.


### 10.2 Sauvegarde à chaud et à froid

Il existe deux principales méthodes de sauvegarde.

| Critère | Sauvegarde à chaud | Sauvegarde à froid |
|---|---|---|
| Application | En fonctionnement | Arrêtée |
| Interruption de service | Généralement non | Oui |
| Cohérence | Dépend du mécanisme utilisé | Plus simple à garantir |
| Complexité | Plus élevée | Faible |
| Utilisation | Services critiques | Maintenance planifiée |

#### Sauvegarde à froid

L'application est arrêtée avant la sauvegarde
afin d'éviter les modifications pendant
la copie des données.

```mermaid
flowchart LR
    A["Arrêter les applications"]
    B["Sauvegarder les données"]
    C["Vérifier la sauvegarde"]
    D["Redémarrer les applications"]

    A --> B --> C --> D

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef backup fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,D process
    class B,C backup
```

#### Sauvegarde à chaud

L'application reste disponible pendant
la sauvegarde.

Cette méthode nécessite des mécanismes
adaptés pour garantir la cohérence des données,
notamment pour les bases de données.

Une simple archive tar réalisée pendant
des écritures applicatives ne garantit
pas une sauvegarde cohérente.


### 10.3 Sauvegarder un volume Docker

Nous allons utiliser un conteneur temporaire
Alpine pour sauvegarder le contenu du volume
vol-formation.

#### 10.3.1 Identifier le volume

```bash
docker volume ls
```

```bash
docker volume inspect vol-formation
```

Identifier les conteneurs utilisant ce volume :

```bash
docker ps -a --filter volume=vol-formation
```

Pour une sauvegarde à froid, arrêter
préalablement les applications qui écrivent
dans ce volume.


#### 10.3.2 Préparer le répertoire de sauvegarde

```bash
mkdir -p ~/docker-backups
```

```bash
chmod 700 ~/docker-backups
```


#### 10.3.3 Architecture de sauvegarde

```mermaid
flowchart TD
    A["Volume vol-formation"]
    B["Conteneur temporaire Alpine"]
    C["/data - Lecture seule"]
    D["/backup - Lecture et écriture"]
    E["Serveur hôte"]
    F["~/docker-backups"]
    G["vol-formation.tar.gz"]

    A --> C
    C --> B
    B -->|tar| D
    D --> F
    E --> F
    F --> G

    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef backup fill:#fef3c7,stroke:#d97706,color:#92400e

    class B,C,D container
    class A,E,F storage
    class G backup
```


#### 10.3.4 Créer une archive de sauvegarde

```bash
docker run --rm \
    -v vol-formation:/data:ro \
    -v "$HOME/docker-backups":/backup \
    alpine:latest \
    tar -czf /backup/vol-formation.tar.gz -C /data .
```

| Option | Description |
|---|---|
| `--rm` | Supprime le conteneur temporaire après son exécution. |
| `/data:ro` | Monte les données en lecture seule. |
| `/backup` | Répertoire de destination de la sauvegarde. |
| `-c` | Crée une archive. |
| `-z` | Compresse avec gzip. |
| `-f` | Définit le nom de l'archive. |
| `-C` | Change le répertoire de travail de tar. |

L'archive est enregistrée sur le serveur hôte,
en dehors du volume sauvegardé.


#### 10.3.5 Vérifier la sauvegarde

```bash
ls -lh ~/docker-backups/
```

Lister le contenu de l'archive :

```bash
tar -tzf ~/docker-backups/vol-formation.tar.gz
```

Vérifier l'intégrité de la compression :

```bash
gzip -t ~/docker-backups/vol-formation.tar.gz
```

Calculer une empreinte de contrôle :

```bash
cd ~/docker-backups

sha256sum vol-formation.tar.gz \
    > vol-formation.tar.gz.sha256
```

Vérifier ultérieurement cette empreinte :

```bash
sha256sum -c vol-formation.tar.gz.sha256
```

Ces vérifications ne remplacent pas
un véritable test de restauration.


### 10.4 Restaurer un volume Docker

Il est recommandé de restaurer les données
dans un nouveau volume afin de ne pas écraser
les données existantes.


#### 10.4.1 Créer un volume de restauration

```bash
docker volume create vol-restauration
```


#### 10.4.2 Restaurer les données

```bash
docker run --rm \
    -v vol-restauration:/data \
    -v "$HOME/docker-backups":/backup:ro \
    alpine:latest \
    tar -xzpf /backup/vol-formation.tar.gz -C /data
```

| Option | Description |
|---|---|
| `-x` | Extrait les fichiers de l'archive. |
| `-z` | Décompresse une archive gzip. |
| `-p` | Préserve les permissions lors de l'extraction. |
| `-f` | Définit l'archive à utiliser. |

```mermaid
flowchart LR
    A["Archive tar.gz"]
    B["Conteneur temporaire"]
    C["Volume vol-restauration"]
    D["Nouveau conteneur"]

    A -->|Extraction| B
    B --> C
    C --> D

    classDef backup fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A backup
    class B,D container
    class C storage
```


#### 10.4.3 Vérifier les données restaurées

```bash
docker run --rm \
    -v vol-restauration:/data:ro \
    alpine:latest \
    ls -lah /data
```

Vérifier également le contenu des fichiers :

```bash
docker run --rm \
    -v vol-restauration:/data:ro \
    alpine:latest \
    cat /data/formation.txt
```

Comparer les données restaurées avec
les données d'origine.

Pour une application réelle, il faut également
vérifier les permissions, les propriétaires
et le fonctionnement de l'application.


#### 10.4.4 Utiliser le volume restauré

```bash
docker run -dit \
    --name application-restauree \
    -v vol-restauration:/data \
    alpine:latest sh
```

Le nouveau conteneur utilise désormais
les données restaurées.

!!! note "Restauration"
    La restauration dans un nouveau volume
    permet de conserver les données d'origine
    jusqu'à la validation du fonctionnement.


### 10.5 Sauvegarder un Bind Mount

Contrairement aux volumes Docker, les Bind Mounts
utilisent directement un chemin du serveur hôte.

Il est donc possible d'utiliser les outils
classiques de sauvegarde Linux.

Exemple de répertoire applicatif :

```text
/srv/application/data
```

#### Sauvegarde

```bash
sudo tar -czf \
    "$HOME/docker-backups/application-data.tar.gz" \
    -C /srv/application/data .
```

#### Restauration

```bash
sudo mkdir -p /srv/application/restauration
```

```bash
sudo tar -xzpf \
    "$HOME/docker-backups/application-data.tar.gz" \
    -C /srv/application/restauration
```

La restauration est effectuée dans un nouveau
répertoire afin de préserver les données existantes.

Les applications utilisant le répertoire source
doivent être arrêtées ou placées dans un état
cohérent avant la sauvegarde.

Les montages tmpfs ne sont pas destinés
à conserver des données persistantes.


### 10.6 Cas particulier des bases de données

Les bases de données nécessitent une attention
particulière.

Une copie des fichiers internes pendant
le fonctionnement du moteur peut produire
une sauvegarde incohérente.

Il est préférable d'utiliser les outils
de sauvegarde fournis par le moteur.

| Base de données | Outil de sauvegarde logique |
|---|---|
| PostgreSQL | pg_dump |
| MySQL | mysqldump |
| MariaDB | mariadb-dump |
| MongoDB | mongodump |

#### 10.6.1 Exemple avec PostgreSQL

```mermaid
flowchart LR
    A["Conteneur PostgreSQL"]
    B["Volume postgres-data"]
    C["pg_dump"]
    D["Archive de sauvegarde"]

    A <--> B
    A --> C
    C --> D

    classDef database fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef backup fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,C database
    class B storage
    class D backup
```

Sauvegarder une base de données :

```bash
docker exec postgres \
    pg_dump -U appuser -Fc appdb \
    > ~/docker-backups/appdb.dump
```

Restaurer dans une base de test préalablement créée :

```bash
docker exec -i postgres \
    pg_restore -U appuser \
    -d appdb_test \
    --exit-on-error \
    < ~/docker-backups/appdb.dump
```

Les noms du conteneur, de l'utilisateur
et des bases doivent être adaptés
à l'environnement.

L'authentification PostgreSQL doit également
être configurée.

!!! warning "Cohérence des bases de données"
    pg_dump sauvegarde une base de données.
    Les rôles et autres objets globaux nécessitent
    une sauvegarde complémentaire, par exemple
    avec pg_dumpall --globals-only.


### 10.7 Automatiser les sauvegardes

Dans un environnement de production,
les sauvegardes doivent être régulières
et automatisées.

#### 10.7.1 Créer un script Bash

Créer le fichier :

```bash
mkdir -p ~/scripts
nano ~/scripts/backup-docker.sh
```

Contenu du script :

```bash
#!/bin/bash

set -euo pipefail
umask 077

VOLUME="vol-formation"
BACKUP_DIR="$HOME/docker-backups"
DATE=$(date +%Y-%m-%d_%H-%M-%S)

ARCHIVE="${VOLUME}_${DATE}.tar.gz"

mkdir -p "$BACKUP_DIR"

# Vérifier que le volume existe
docker volume inspect "$VOLUME" > /dev/null

# Créer la sauvegarde
docker run --rm \
    -v "$VOLUME":/data:ro \
    -v "$BACKUP_DIR":/backup \
    alpine:latest \
    tar -czf "/backup/${ARCHIVE}.partial" -C /data .

# Vérifier la sauvegarde
gzip -t "$BACKUP_DIR/${ARCHIVE}.partial"

# Publier l'archive validée
mv "$BACKUP_DIR/${ARCHIVE}.partial" \
   "$BACKUP_DIR/$ARCHIVE"

# Générer une empreinte
cd "$BACKUP_DIR"
sha256sum "$ARCHIVE" > "${ARCHIVE}.sha256"

echo "Sauvegarde terminée : $ARCHIVE"
```

Ce script suppose que les données sont
stables pendant la sauvegarde.

Il ne gère pas automatiquement l'arrêt
des applications ni la cohérence des
bases de données.


#### 10.7.2 Rendre le script exécutable

```bash
chmod +x ~/scripts/backup-docker.sh
```

Exécution manuelle :

```bash
~/scripts/backup-docker.sh
```


#### 10.7.3 Planifier avec Cron

```bash
crontab -e
```

Exemple de sauvegarde quotidienne à 2 heures :

```cron
0 2 * * * /bin/bash "$HOME/scripts/backup-docker.sh" >> "$HOME/docker-backup.log" 2>&1
```

L'utilisateur exécutant la tâche Cron
doit disposer des droits nécessaires
pour accéder au moteur Docker.

Il faut également vérifier que Docker
est accessible dans l'environnement Cron.


#### 10.7.4 Politique de rétention

La rétention définit la durée de conservation
des sauvegardes.

Exemple de politique :

| Fréquence | Conservation |
|---|---|
| Quotidienne | 7 jours |
| Hebdomadaire | 4 semaines |
| Mensuelle | 12 mois |

Le script précédent réalise uniquement
la sauvegarde quotidienne.

La rotation hebdomadaire, mensuelle
et la suppression des anciennes archives
doivent être configurées séparément.


### 10.8 Bonnes pratiques en production

#### 10.8.1 Appliquer la règle 3-2-1

La règle 3-2-1 consiste à conserver :

- 3 copies des données, original compris.
- 2 types de supports de stockage différents.
- 1 copie externalisée.

```mermaid
flowchart TD
    A["Données originales"]
    B["Copie sur un stockage local distinct"]
    C["Copie externalisée"]

    A --> B
    A --> C

    classDef production fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef backup fill:#dcfce7,stroke:#16a34a,color:#166534

    class A production
    class B,C backup
```


#### 10.8.2 Comprendre le RPO et le RTO

| Indicateur | Description |
|---|---|
| RPO - Recovery Point Objective | Perte maximale de données acceptable, exprimée en durée. |
| RTO - Recovery Time Objective | Durée maximale cible pour rétablir le service. |

Par exemple, une sauvegarde quotidienne
peut entraîner une perte allant jusqu'à
24 heures de données, voire davantage
en cas d'échec des sauvegardes.


#### 10.8.3 Recommandations

- Automatiser les sauvegardes.
- Surveiller les échecs de sauvegarde.
- Tester régulièrement les restaurations.
- Externaliser les archives.
- Chiffrer les sauvegardes sensibles.
- Définir une politique de rétention.
- Vérifier les permissions et les propriétaires.
- Sauvegarder également les configurations applicatives.
- Documenter les procédures de restauration.

Les volumes, les fichiers Docker Compose,
les configurations et les secrets nécessaires
doivent être pris en compte dans la stratégie
de reprise, avec une protection adaptée.


### 10.9 Conclusion

La sauvegarde des données constitue une
étape essentielle dans l'administration
des environnements Docker.

| Commande | Utilisation |
|---|---|
| `docker volume inspect` | Identifier un volume. |
| `docker ps -a --filter volume=` | Identifier les conteneurs associés. |
| `tar -czf` | Créer une archive compressée. |
| `tar -tzf` | Lister le contenu d'une archive. |
| `tar -xzpf` | Restaurer les fichiers. |
| `gzip -t` | Vérifier une archive gzip. |
| `sha256sum` | Contrôler l'intégrité des fichiers. |
| `pg_dump` | Sauvegarder une base PostgreSQL. |
| `pg_restore` | Restaurer une archive PostgreSQL. |
| `crontab -e` | Planifier les sauvegardes. |

!!! success "À retenir"
    Une stratégie de sauvegarde est réellement
    validée lorsque les données peuvent être
    restaurées et que l'application fonctionne
    correctement après la restauration.





## 11. Migration des données Docker

### 11.1 Comprendre la migration des données

La migration consiste à déplacer les données
d'un environnement vers un autre tout en
préservant leur intégrité et leur disponibilité.

Elle peut être nécessaire dans plusieurs situations :

- Remplacement d'un serveur Docker.
- Migration vers une nouvelle infrastructure.
- Changement de solution de stockage.
- Migration d'un Bind Mount vers un volume Docker.
- Déplacement d'une application vers un autre environnement.
- Mise en place d'un plan de reprise d'activité.

```mermaid
flowchart LR
    A["Environnement source"]
    B["Données persistantes"]
    C["Migration"]
    D["Nouveau stockage"]
    E["Environnement cible"]

    A --> B --> C --> D --> E

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef migration fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,E app
    class B,D storage
    class C migration
```

| Sauvegarde | Migration |
|---|---|
| Protéger les données | Déplacer les données |
| Permettre une restauration | Changer d'environnement |
| Conserver un historique | Assurer la continuité applicative |
| Opération régulière | Opération généralement planifiée |

!!! info "Important"
    La migration d'une image Docker ne permet
    pas de migrer automatiquement les données
    stockées dans ses volumes.


### 11.2 Migration entre deux volumes Docker

Nous allons copier les données du volume
vol-formation vers un nouveau volume
vol-migration sur le même serveur Docker.

#### 11.2.1 Architecture

```mermaid
flowchart LR
    A["vol-formation"]
    B["/source - RO"]
    C["Conteneur temporaire Alpine"]
    D["/destination - RW"]
    E["vol-migration"]

    A --> B --> C --> D --> E

    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef readonly fill:#fef3c7,stroke:#d97706,color:#92400e

    class A,E storage
    class C,D container
    class B readonly
```

#### 11.2.2 Vérifier le volume source

```bash
docker volume inspect vol-formation
```

Identifier les conteneurs associés :

```bash
docker ps -a --filter volume=vol-formation
```

Arrêter les applications qui écrivent dans
le volume avant de commencer la migration.


#### 11.2.3 Créer le volume de destination

```bash
docker volume create vol-migration
```

Le volume de destination doit être vide.


#### 11.2.4 Copier les données

```bash
docker run --rm \
    -v vol-formation:/source:ro \
    -v vol-migration:/destination \
    alpine:latest \
    cp -a /source/. /destination/
```

| Paramètre | Description |
|---|---|
| /source:ro | Volume source en lecture seule. |
| /destination | Nouveau volume accessible en écriture. |
| cp -a | Copie récursive avec conservation des attributs pris en charge. |
| /source/. | Copie le contenu, y compris les fichiers cachés. |
| --rm | Supprime le conteneur temporaire. |

Cette méthode convient aux fichiers classiques.

Pour des données utilisant des ACL, des attributs
étendus ou des fonctionnalités spécifiques du
système de fichiers, utiliser un outil de copie
adapté, tel que rsync avec les options nécessaires.


#### 11.2.5 Vérifier les données

```bash
docker run --rm \
    -v vol-migration:/data:ro \
    alpine:latest \
    ls -lah /data
```

Comparer le contenu des deux volumes :

```bash
docker run --rm \
    -v vol-formation:/source:ro \
    -v vol-migration:/destination:ro \
    alpine:latest \
    diff -r /source /destination
```

L'absence de différences indique que
le contenu comparé est identique.

Cette vérification ne garantit pas à elle seule
la conservation de toutes les métadonnées.


#### 11.2.6 Utiliser le nouveau volume

```bash
docker run -dit \
    --name stockage-migration \
    -v vol-migration:/data \
    alpine:latest sh
```

```bash
docker exec stockage-migration ls -lah /data
```

!!! success "À retenir"
    Le volume source reste disponible après
    la migration et peut être conservé
    temporairement pour permettre un retour arrière.


### 11.3 Migration entre deux serveurs Docker

Un volume Docker local n'est pas automatiquement
accessible depuis un autre serveur Docker.

Il est donc nécessaire de transférer ses données.


#### 11.3.1 Architecture

```mermaid
flowchart LR
    subgraph SOURCE["Serveur Docker source"]
        A["Volume vol-formation"]
        B["Archive tar.gz"]

        A --> B
    end

    subgraph DESTINATION["Serveur Docker cible"]
        C["Archive transférée"]
        D["Nouveau volume"]
        E["Application Docker"]

        C --> D --> E
    end

    B -->|SCP / SSH| C

    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef backup fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A,D storage
    class B,C backup
    class E app
```

#### 11.3.2 Environnement de migration

| Composant | Valeur d'exemple |
|---|---|
| Serveur source | zone-B24 |
| Serveur cible | zone-B45 |
| Volume source | vol-formation |
| Volume cible | vol-formation |
| Protocole de transfert | SCP / SSH |

Les deux serveurs doivent disposer de Docker.

L'accès SSH au serveur cible doit être
fonctionnel.


#### 11.3.3 Sauvegarder le volume source

Après avoir arrêté les applications
qui écrivent dans le volume :

```bash
mkdir -p ~/docker-backups
chmod 700 ~/docker-backups
```

```bash
docker run --rm \
    -v vol-formation:/data:ro \
    -v "$HOME/docker-backups":/backup \
    alpine:latest \
    tar -czf /backup/vol-formation.tar.gz -C /data .
```

Générer une empreinte de contrôle :

```bash
cd ~/docker-backups

sha256sum vol-formation.tar.gz \
    > vol-formation.tar.gz.sha256
```


#### 11.3.4 Transférer les données vers le serveur cible

Créer le répertoire distant :

```bash
ssh dev@zone-B45 \
    'mkdir -p ~/docker-backups && chmod 700 ~/docker-backups'
```

Transférer les fichiers :

```bash
scp vol-formation.tar.gz \
    vol-formation.tar.gz.sha256 \
    dev@zone-B45:~/docker-backups/
```

Le nom d'utilisateur et le nom du serveur
doivent être adaptés à l'environnement.


#### 11.3.5 Vérifier le transfert

Se connecter au serveur cible :

```bash
ssh dev@zone-B45
```

```bash
cd ~/docker-backups

sha256sum -c vol-formation.tar.gz.sha256
```

Résultat attendu :

```text
vol-formation.tar.gz: OK
```

Cette vérification permet de détecter
une éventuelle altération de l'archive
pendant le transfert.


#### 11.3.6 Restaurer le volume sur le serveur cible

Créer un volume de destination vide :

```bash
docker volume create vol-formation
```

Restaurer les données :

```bash
docker run --rm \
    -v vol-formation:/data \
    -v "$HOME/docker-backups":/backup:ro \
    alpine:latest \
    tar -xzpf /backup/vol-formation.tar.gz -C /data
```

Vérifier le contenu :

```bash
docker run --rm \
    -v vol-formation:/data:ro \
    alpine:latest \
    ls -lah /data
```


#### 11.3.7 Redéployer l'application

```bash
docker run -dit \
    --name application-migree \
    -v vol-formation:/data \
    alpine:latest sh
```

```bash
docker exec application-migree ls -lah /data
```

Pour une application réelle, il faut également
reproduire sa configuration :

- Image Docker et version.
- Variables d'environnement.
- Réseaux Docker.
- Ports exposés.
- Volumes et Bind Mounts.
- Secrets et certificats.
- Fichiers Docker Compose.

!!! warning "Bases de données"
    Pour PostgreSQL, MySQL ou MariaDB,
    privilégier les outils de sauvegarde
    et de restauration natifs.

    Une migration physique nécessite de
    respecter les contraintes de compatibilité
    du moteur de base de données.


### 11.4 Migration d'un Bind Mount vers un volume Docker

Une application peut initialement utiliser
un répertoire du serveur hôte, puis évoluer
vers un stockage géré par Docker.


#### 11.4.1 Architecture

```mermaid
flowchart LR
    A["/srv/formation-docker/data"]
    B["Bind Mount"]
    C["Conteneur temporaire"]
    D["Volume Docker vol-app-data"]
    E["Application"]

    A --> B --> C --> D --> E

    classDef host fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef container fill:#dbeafe,stroke:#2563eb,color:#1e40af

    class A,B host
    class D storage
    class C,E container
```


#### 11.4.2 Créer le volume

```bash
docker volume create vol-app-data
```


#### 11.4.3 Copier les données

Après avoir arrêté les écritures applicatives :

```bash
docker run --rm \
    --mount type=bind,source=/srv/formation-docker/data,target=/source,readonly \
    --mount type=volume,source=vol-app-data,target=/destination \
    alpine:latest \
    cp -a /source/. /destination/
```


#### 11.4.4 Vérifier les données

```bash
docker run --rm \
    -v vol-app-data:/data:ro \
    alpine:latest \
    ls -lah /data
```


#### 11.4.5 Modifier la configuration du conteneur

Ancienne configuration :

```bash
-v /srv/formation-docker/data:/data
```

Nouvelle configuration :

```bash
-v vol-app-data:/data
```

Il est nécessaire de recréer le conteneur
pour modifier sa configuration de montage.

Le répertoire source doit être conservé
jusqu'à la validation de la migration.


### 11.5 Validation et retour arrière

Une migration ne doit pas être considérée
comme terminée immédiatement après
la copie des données.

Il faut également vérifier le fonctionnement
de l'application sur le nouvel environnement.

```mermaid
flowchart TD
    A["Sauvegarder les données"]
    B["Arrêter les écritures"]
    C["Effectuer la migration"]
    D["Vérifier les données"]
    E["Démarrer l'application cible"]
    F{"Application fonctionnelle ?"}
    G["Valider la migration"]
    H["Retour arrière contrôlé"]

    A --> B --> C --> D --> E --> F
    F -->|Oui| G
    F -->|Non| H

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A,B,C,D,E process
    class F decision
    class G success
    class H danger
```

| Vérification | Objectif |
|---|---|
| Intégrité des fichiers | Vérifier les données transférées. |
| UID et GID | Vérifier les propriétaires. |
| Permissions | Garantir les accès applicatifs. |
| Capacité du stockage | Vérifier l'espace disponible. |
| Journaux applicatifs | Détecter les erreurs. |
| Tests fonctionnels | Valider le service. |

Commandes utiles :

```bash
docker ps
```

```bash
docker logs --tail 100 application-migree
```

```bash
docker exec application-migree df -h /data
```

```bash
docker exec application-migree ls -lan /data
```

!!! warning "Retour arrière"
    Si l'application cible a déjà reçu de nouvelles
    données, un retour vers l'ancien volume peut
    entraîner leur perte.

    Il faut arrêter les écritures sur la cible
    et prévoir une réconciliation des données
    avant de revenir à l'environnement source.


### 11.6 Bonnes pratiques de migration

- Effectuer une sauvegarde avant toute migration.
- Vérifier la capacité du stockage cible.
- Planifier une fenêtre de maintenance.
- Arrêter ou coordonner les écritures applicatives.
- Préserver les permissions et les propriétaires.
- Vérifier la compatibilité des versions applicatives.
- Contrôler l'intégrité des données transférées.
- Tester l'application après la migration.
- Éviter les écritures simultanées sur la source et la cible.
- Prévoir une procédure de retour arrière.
- Conserver temporairement les données d'origine.

!!! danger "Suppression des données"
    Ne pas supprimer le volume source avant
    la validation complète de la migration.


### 11.7 Conclusion

La migration des données Docker permet
de déplacer les applications entre différents
environnements tout en conservant leurs
données persistantes.

| Commande | Utilisation |
|---|---|
| docker volume create | Créer le volume cible. |
| docker volume inspect | Identifier le stockage. |
| cp -a | Copier les données et leurs attributs classiques. |
| tar -czf | Créer une archive. |
| tar -xzpf | Restaurer une archive. |
| scp | Transférer les fichiers entre serveurs. |
| sha256sum | Vérifier l'intégrité des archives. |
| diff -r | Comparer le contenu des répertoires. |
| docker logs | Vérifier le fonctionnement applicatif. |

!!! success "À retenir"
    Une migration réussie ne consiste pas
    uniquement à copier les données.

    Elle doit garantir leur intégrité,
    la continuité du service et la possibilité
    d'un retour arrière maîtrisé.










## 12. Bonnes pratiques de gestion du stockage Docker en production

### 12.1 Choisir le type de stockage adapté

Le choix du stockage dépend de la nature des
données et des besoins de l'application.

| Type de stockage | Utilisation recommandée |
|---|---|
| Volume Docker | Bases de données et données applicatives persistantes. |
| Bind Mount | Fichiers de configuration et répertoires administrés depuis l'hôte. |
| tmpfs | Données temporaires ne nécessitant pas de persistance. |
| Stockage réseau | Données partagées entre plusieurs serveurs. |
| Couche d'écriture | Fichiers non persistants propres au conteneur. |

```mermaid
flowchart TD
    A["Données applicatives"]
    B{"Persistance nécessaire ?"}
    C{"Accès depuis plusieurs serveurs ?"}
    D{"Chemin imposé sur l'hôte ?"}

    E["tmpfs ou couche d'écriture"]
    F["Stockage réseau"]
    G["Bind Mount"]
    H["Volume Docker"]

    A --> B
    B -->|Non| E
    B -->|Oui| C
    C -->|Oui| F
    C -->|Non| D
    D -->|Oui| G
    D -->|Non| H

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef decision fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A process
    class B,C,D decision
    class E,F,G,H storage
```

!!! tip "Recommandation"
    Privilégier les volumes nommés pour les données
    persistantes lorsque l'application ne nécessite
    pas un chemin spécifique sur le serveur hôte.


### 12.2 Séparer le stockage Docker du système

En production, il est recommandé de placer
les données Docker sur un système de fichiers
dédié lorsque l'infrastructure le permet.

Cette séparation permet notamment de limiter
les risques de saturation de la partition système.

Dans notre environnement de formation zone-B24,
nous utilisons un volume logique LVM de 40 Go
monté sur /var/lib/docker.

```mermaid
flowchart TD
    A["Serveur Docker - zone-B24"]

    B["Disque système"]
    C["Stockage LVM dédié"]

    D["Partition racine /"]
    E["vg_docker"]
    F["lv_docker - 40 Go"]
    G["/var/lib/docker"]

    H["Images"]
    I["Conteneurs"]
    J["Volumes"]
    K["containerd"]

    A --> B
    A --> C

    B --> D
    C --> E --> F --> G

    G --> H
    G --> I
    G --> J
    G --> K

    classDef system fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef docker fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class B,D system
    class A,H,I,J,K docker
    class C,E,F,G storage
```

Vérifier le stockage Docker :

```bash
docker info --format '{{.DockerRootDir}}'
```

```bash
findmnt /var/lib/docker
```

```bash
df -hT /var/lib/docker
```

```bash
sudo lvs
```

Cette architecture facilite :

- La supervision de la capacité.
- L'extension du stockage avec LVM.
- La séparation des données Docker et du système.
- La maintenance de l'infrastructure.

!!! warning "Attention"
    Le stockage de containerd peut être situé
    dans un répertoire différent de celui de Docker.

    Il faut vérifier sa configuration afin
    d'éviter une saturation de la partition racine.

    Le montage du stockage dédié doit également
    être disponible avant le démarrage des services.


### 12.3 Utiliser une convention de nommage

Les volumes doivent être facilement identifiables.

Éviter les noms génériques :

```text
data
volume1
test
backup
```

Privilégier des noms explicites :

```text
prod-django-media
prod-postgres-data
prod-grafana-data
preprod-mysql-data
dev-redis-data
```

Une convention possible est :

```text
<environnement>-<application>-<fonction>
```

Il est également possible d'utiliser des labels.

```bash
docker volume create \
    --label environment=production \
    --label application=postgres \
    --label purpose=database \
    prod-postgres-data
```

Lister les volumes de production :

```bash
docker volume ls \
    --filter label=environment=production
```

Les labels facilitent l'inventaire,
l'automatisation et l'identification
des ressources.


### 12.4 Séparer les données selon leur fonction

Il est préférable d'utiliser des volumes
distincts pour les différentes catégories
de données applicatives.

Exemple d'une architecture Django :

```mermaid
flowchart TD
    A["Client HTTP"]
    B["Nginx"]
    C["Django / Gunicorn"]
    D["PostgreSQL"]

    E["prod-django-static"]
    F["prod-django-media"]
    G["prod-postgres-data"]

    A --> B
    B --> C
    C --> D

    C -->|RW| E
    C -->|RW| F

    E -->|RO| B
    F -->|RO| B

    D --> G

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,D app
    class E,F,G storage
```

| Volume | Contenu |
|---|---|
| prod-django-static | Fichiers statiques. |
| prod-django-media | Fichiers utilisateurs destinés à être servis. |
| prod-postgres-data | Données internes PostgreSQL. |

Cette séparation permet d'appliquer
des permissions, des politiques de sauvegarde
et des règles de rétention différentes.


### 12.5 Sécuriser les accès au stockage

Appliquer le principe du moindre privilège.

Les principales recommandations sont :

- Utiliser des utilisateurs non-root lorsque possible.
- Configurer correctement les UID et GID.
- Monter les données en lecture seule lorsque possible.
- Éviter les permissions chmod 777.
- Limiter les Bind Mounts aux chemins nécessaires.
- Ne pas exposer inutilement les fichiers sensibles.
- Éviter de monter le socket Docker dans les applications.

Exemple de montage en lecture seule :

```bash
docker run -d \
    --name nginx-prod \
    --mount type=volume,source=prod-django-static,target=/usr/share/nginx/html,readonly \
    nginx:alpine
```

Vérifier les permissions du montage :

```bash
docker inspect nginx-prod \
    --format '{{json .Mounts}}' | jq .
```

!!! danger "Accès au serveur hôte"
    Le montage de répertoires sensibles comme
    /etc, /root ou /var/run/docker.sock peut
    compromettre la sécurité du serveur.

    Le montage du socket Docker en lecture seule
    ne suffit pas à empêcher les opérations
    privilégiées via l'API Docker.


### 12.6 Déclarer les volumes dans Docker Compose

En production, il est préférable de déclarer
les montages dans des fichiers de configuration
versionnés plutôt que de dépendre uniquement
de commandes docker run exécutées manuellement.

Exemple de fichier compose.yaml :

```yaml
services:
  nginx:
    image: nginx:alpine
    restart: unless-stopped

    ports:
      - "127.0.0.1:8080:80"

    volumes:
      - web-data:/usr/share/nginx/html:ro

volumes:
  web-data:
    name: prod-nginx-data
```

Déployer le service :

```bash
docker compose up -d
```

Vérifier les volumes :

```bash
docker volume ls
```

#### Utiliser un volume externe

Un volume existant peut être déclaré
comme externe dans Docker Compose.

```yaml
volumes:
  web-data:
    external: true
    name: prod-nginx-data
```

Le volume doit avoir été créé au préalable.

```bash
docker volume create prod-nginx-data
```

Docker Compose utilise alors ce volume
sans gérer sa création ni sa suppression.

!!! warning "Suppression des volumes"
    La commande docker compose down -v
    peut supprimer les volumes non externes
    déclarés dans le projet ainsi que les
    volumes anonymes associés.

    Les volumes déclarés external: true
    ne sont pas supprimés par Docker Compose.

    Cela ne les protège pas contre une
    suppression manuelle.

Docker Compose sera étudié plus en détail
dans un prochain chapitre.


### 12.7 Superviser l'utilisation du stockage

La saturation du stockage peut entraîner
des interruptions de service et des erreurs
applicatives.

#### Vérifier l'espace disque

```bash
df -hT
```

#### Vérifier les inodes disponibles

```bash
df -i
```

#### Vérifier l'utilisation du stockage Docker

```bash
docker system df
```

Pour obtenir davantage de détails :

```bash
docker system df -v
```

#### Identifier les répertoires volumineux

```bash
sudo du -xhd1 /var/lib/docker | sort -hr
```

#### Indicateurs à superviser

| Indicateur | Objectif |
|---|---|
| Espace disque | Prévenir la saturation. |
| Inodes | Prévenir l'impossibilité de créer des fichiers. |
| Latence disque | Détecter les problèmes de performance. |
| IOPS | Observer les opérations d'entrée et de sortie. |
| Taille des volumes | Suivre la croissance des données. |
| Taille des journaux | Éviter une consommation excessive. |
| État des sauvegardes | Détecter les échecs de sauvegarde. |

Exemple de seuils de supervision :

| Utilisation disque | Niveau |
|---|---|
| Moins de 70 % | Normal |
| De 70 à moins de 85 % | Avertissement |
| De 85 à moins de 95 % | Critique |
| À partir de 95 % | Urgent |

Ces seuils sont indicatifs et doivent être
adaptés à la croissance des données,
à la capacité et aux exigences du service.

Des outils tels que Prometheus, Node Exporter,
Grafana, Zabbix ou Nagios peuvent être utilisés
pour superviser l'infrastructure.


### 12.8 Limiter la taille des journaux Docker

Les journaux des conteneurs peuvent occuper
une quantité importante d'espace disque.

Avec le pilote json-file, il est recommandé
de configurer une rotation des journaux.

Exemple de configuration dans :

```text
/etc/docker/daemon.json
```

```json
{
    "log-driver": "json-file",
    "log-opts": {
        "max-size": "10m",
        "max-file": "3"
    }
}
```

| Paramètre | Description |
|---|---|
| log-driver | Pilote de journalisation. |
| max-size | Taille maximale cible d'un fichier de journal. |
| max-file | Nombre maximal de fichiers conservés. |

Cette configuration représente environ
30 Mo de journaux par conteneur.

Valider la configuration :

```bash
sudo dockerd --validate \
    --config-file=/etc/docker/daemon.json
```

Appliquer la configuration pendant
une fenêtre de maintenance :

```bash
sudo systemctl restart docker
```

Vérifier le pilote de journalisation :

```bash
docker info --format '{{.LoggingDriver}}'
```

Vérifier la configuration d'un conteneur :

```bash
docker inspect nginx-prod \
    --format '{{json .HostConfig.LogConfig}}'
```

!!! warning "Application de la configuration"
    Ne pas écraser une configuration daemon.json
    existante. Il faut fusionner les paramètres.

    Les nouveaux paramètres de journalisation
    s'appliquent aux nouveaux conteneurs.

    Les conteneurs existants doivent être recréés
    pour bénéficier de cette configuration.

    Le redémarrage de Docker peut également
    provoquer une interruption de service.


### 12.9 Nettoyer le stockage avec précaution

Les ressources Docker inutilisées peuvent
consommer de l'espace disque.

Avant toute suppression, effectuer un inventaire.

```bash
docker system df -v
```

Identifier les volumes non référencés :

```bash
docker volume ls --filter dangling=true
```

Identifier les conteneurs arrêtés :

```bash
docker ps -a --filter status=exited
```

| Commande | Action |
|---|---|
| docker container prune | Supprime les conteneurs arrêtés. |
| docker image prune | Supprime les images dangling. |
| docker image prune -a | Supprime les images non utilisées par des conteneurs. |
| docker volume prune | Supprime les volumes anonymes locaux inutilisés. |
| docker volume prune -a | Inclut les volumes nommés locaux inutilisés. |
| docker builder prune | Nettoie le cache de construction inutilisé. |
| docker system prune | Nettoie plusieurs catégories de ressources inutilisées. |

!!! danger "Nettoyage en production"
    Un volume non utilisé par un conteneur
    peut contenir des données importantes.

    Ne jamais automatiser une suppression
    globale des volumes sans inventaire,
    validation et politique de conservation.

    Ne pas supprimer manuellement les fichiers
    internes de /var/lib/docker.


### 12.10 Mettre en place une stratégie de sauvegarde

Une infrastructure Docker en production
doit disposer d'une stratégie de sauvegarde
adaptée à la criticité des applications.

```mermaid
flowchart LR
    A["Volumes de production"]
    B["Sauvegarde automatisée"]
    C["Stockage indépendant"]
    D["Copie externalisée"]
    E["Test de restauration"]

    A --> B --> C --> D
    C --> E

    classDef production fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef backup fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef validation fill:#fef3c7,stroke:#d97706,color:#92400e

    class A production
    class B,C,D backup
    class E validation
```

Les éléments essentiels sont :

- La règle de sauvegarde 3-2-1.
- L'automatisation des sauvegardes.
- La surveillance des échecs.
- Le chiffrement des données sensibles.
- La définition du RPO et du RTO.
- La politique de rétention.
- Les tests réguliers de restauration.

La persistance, la réplication et les snapshots
ne remplacent pas une stratégie de sauvegarde
indépendante.


### 12.11 Checklist de mise en production

Avant de déployer une application Docker,
vérifier les éléments suivants.

- [ ] Le stockage est correctement dimensionné.
- [ ] Les données persistantes utilisent des montages adaptés.
- [ ] Les volumes possèdent des noms explicites.
- [ ] Les données sont séparées selon leur fonction.
- [ ] Les UID et GID sont correctement configurés.
- [ ] Les accès en écriture sont limités.
- [ ] Les configurations de déploiement sont documentées.
- [ ] La rotation des journaux est configurée.
- [ ] L'espace disque et les inodes sont supervisés.
- [ ] Les sauvegardes sont automatisées.
- [ ] Une restauration a été testée.
- [ ] Une procédure de migration et de retour arrière existe.


### 12.12 Conclusion

La gestion du stockage Docker en production
repose sur plusieurs principes fondamentaux.

```mermaid
flowchart TD
    A["Stockage Docker en production"]

    B["Persistance"]
    C["Sécurité"]
    D["Performance"]
    E["Supervision"]
    F["Sauvegarde"]
    G["Automatisation"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G

    H["Infrastructure fiable et maintenable"]

    B --> H
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H

    classDef docker fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef practice fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef success fill:#dcfce7,stroke:#16a34a,color:#166534

    class A docker
    class B,C,D,E,F,G practice
    class H success
```

!!! success "À retenir"
    Une infrastructure Docker professionnelle
    ne repose pas uniquement sur le déploiement
    des conteneurs.

    Elle doit également garantir la persistance,
    la sécurité, la supervision et la capacité
    de récupération des données.





## 13. Conclusion générale

Dans ce chapitre, nous avons étudié les différents
mécanismes de stockage Docker permettant de gérer,
conserver, partager et sécuriser les données
des applications conteneurisées.


### 13.1 Synthèse des types de stockage

```mermaid
flowchart TD
    A["Stockage Docker"]

    B["Couche d'écriture"]
    C["Volumes Docker"]
    D["Bind Mounts"]
    E["tmpfs"]

    F["Données éphémères"]
    G["Données persistantes"]
    H["Fichiers du serveur hôte"]
    I["Données temporaires en mémoire"]

    A --> B
    A --> C
    A --> D
    A --> E

    B --> F
    C --> G
    D --> H
    E --> I

    classDef docker fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef temporary fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef memory fill:#f3e8ff,stroke:#9333ea,color:#6b21a8

    class A docker
    class C,D,G,H storage
    class B,F temporary
    class E,I memory
```

| Critère | Couche d'écriture | Volume | Bind Mount | tmpfs |
|---|---|---|---|---|
| Persistance après suppression du conteneur | Non | Oui* | Oui | Non |
| Gestion par Docker | Oui | Oui | Non | Oui |
| Partage entre conteneurs | Non directement | Oui | Oui | Non directement |
| Accès depuis l'hôte | Déconseillé | Déconseillé directement | Oui | Non directement |
| Montage en lecture seule | Racine du conteneur | Oui | Oui | Oui |
| Stockage en mémoire | Non par défaut | Non par défaut | Selon la source | Oui |
| Utilisation principale | Fichiers éphémères | Données persistantes | Configuration | Données temporaires |

*À condition que le volume ne soit pas supprimé.

Les données tmpfs peuvent également être transférées
vers le swap selon la configuration du système.


### 13.2 Choisir le stockage selon le besoin

| Besoin applicatif | Solution recommandée |
|---|---|
| Données PostgreSQL ou MySQL | Volume Docker |
| Fichiers utilisateurs Django | Volume Docker |
| Configuration Nginx | Bind Mount en lecture seule |
| Développement d'une application | Bind Mount |
| Cache temporaire | tmpfs |
| Fichiers temporaires sensibles | tmpfs avec protections adaptées |
| Partage entre plusieurs conteneurs | Volume partagé |
| Partage entre plusieurs serveurs | Stockage réseau compatible |
| Sauvegarde des données | Stockage indépendant et externalisé |


### 13.3 Cycle de vie des données

```mermaid
flowchart LR
    A["Création du stockage"]
    B["Montage dans un conteneur"]
    C["Utilisation des données"]
    D["Supervision"]
    E["Sauvegarde"]
    F["Restauration ou migration"]

    A --> B --> C --> D --> E --> F

    F -.-> B

    classDef process fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,B,C,D process
    class E,F storage
```

La gestion du stockage ne se limite pas à
la création et au montage des volumes.

Elle comprend également la gestion des permissions,
la supervision, la sauvegarde, la restauration
et la migration des données.


### 13.4 Récapitulatif des commandes essentielles

#### Gestion des volumes

| Commande | Description |
|---|---|
| `docker volume create NOM` | Créer un volume. |
| `docker volume ls` | Lister les volumes. |
| `docker volume inspect NOM` | Inspecter un volume. |
| `docker volume rm NOM` | Supprimer un volume inutilisé. |
| `docker volume ls --filter dangling=true` | Identifier les volumes non référencés. |
| `docker volume prune` | Supprimer les volumes anonymes locaux inutilisés. |
| `docker volume prune -a` | Inclure les volumes nommés locaux inutilisés. |

#### Gestion des montages

| Commande ou option | Description |
|---|---|
| `-v vol-data:/data` | Monter un volume Docker. |
| `-v /srv/data:/data` | Monter un Bind Mount. |
| `-v vol-data:/data:ro` | Monter un volume en lecture seule. |
| `--mount type=volume` | Déclarer un montage de type volume. |
| `--mount type=bind` | Déclarer un Bind Mount. |
| `--mount type=tmpfs` | Déclarer un montage tmpfs. |
| `--tmpfs /cache:size=64m` | Créer un montage tmpfs limité à 64 Mio. |
| `docker inspect CONTENEUR` | Inspecter les montages d'un conteneur. |
| `docker ps -a --filter volume=NOM` | Identifier les conteneurs utilisant un volume. |

#### Supervision et diagnostic

| Commande | Description |
|---|---|
| `docker system df` | Consulter l'utilisation du stockage Docker. |
| `docker system df -v` | Afficher les informations détaillées. |
| `docker diff CONTENEUR` | Observer les modifications de la couche d'écriture. |
| `docker stats --no-stream` | Consulter la consommation des ressources. |
| `df -hT` | Vérifier l'espace disque et les systèmes de fichiers. |
| `df -i` | Vérifier les inodes disponibles. |
| `du -sh` | Mesurer la taille d'un répertoire. |
| `findmnt` | Identifier les systèmes de fichiers montés. |
| `ls -ln` | Vérifier les propriétaires numériques. |
| `id` | Identifier les UID et GID. |
| `free -h` | Vérifier l'utilisation de la mémoire. |

#### Sauvegarde et migration

| Commande | Description |
|---|---|
| `tar -czf` | Créer une archive compressée. |
| `tar -tzf` | Lister le contenu d'une archive. |
| `tar -xzpf` | Restaurer une archive. |
| `sha256sum` | Calculer ou vérifier une empreinte. |
| `cp -a` | Copier les données avec leurs attributs classiques. |
| `scp` | Transférer des fichiers entre serveurs. |
| `rsync` | Synchroniser des fichiers et des répertoires. |
| `pg_dump` | Sauvegarder une base PostgreSQL. |
| `pg_restore` | Restaurer une archive PostgreSQL. |

!!! warning "Commandes de suppression"
    Toujours vérifier les ressources concernées
    avant d'utiliser les commandes rm et prune.

    Un volume inutilisé peut contenir des données
    importantes.


### 13.5 Compétences acquises

À l'issue de ce chapitre, vous devez être capable de :

- Comprendre l'architecture du stockage Docker.
- Distinguer les données persistantes et éphémères.
- Créer et administrer des volumes Docker.
- Configurer des Bind Mounts.
- Utiliser des montages tmpfs.
- Gérer les permissions et les propriétaires.
- Partager des données entre plusieurs conteneurs.
- Diagnostiquer les problèmes de stockage.
- Sauvegarder et restaurer les données.
- Migrer les données entre plusieurs environnements.
- Superviser la consommation du stockage.
- Appliquer les bonnes pratiques en production.


### 13.6 Les règles fondamentales à retenir

!!! success "Règle 1 — Persistance"
    Les données importantes doivent être stockées
    indépendamment de la couche d'écriture du conteneur.

!!! success "Règle 2 — Sécurité"
    Chaque conteneur doit disposer uniquement
    des permissions nécessaires à son fonctionnement.

!!! success "Règle 3 — Supervision"
    L'espace disque, les inodes et la croissance
    des données doivent être surveillés régulièrement.

!!! success "Règle 4 — Sauvegarde"
    Un volume persistant n'est pas une sauvegarde.
    Les données doivent être sauvegardées sur
    un stockage indépendant.

!!! success "Règle 5 — Restauration"
    Une sauvegarde doit être validée par
    des tests réguliers de restauration.

!!! success "Règle 6 — Automatisation"
    Les configurations, les montages et les procédures
    doivent être documentés, reproductibles et automatisés.


### 13.7 Conclusion du chapitre

La maîtrise du stockage Docker est indispensable
pour déployer des applications fiables,
sécurisées et maintenables.

Les conteneurs peuvent être supprimés,
remplacés ou redéployés sans perdre les données
lorsque le stockage persistant est correctement
configuré.

Dans un environnement professionnel,
la gestion du stockage doit être intégrée
à une stratégie globale comprenant la sécurité,
la supervision, la sauvegarde et l'automatisation.

!!! success "Fin du chapitre 05"
    Vous avez terminé le chapitre consacré
    à la gestion des volumes et du stockage Docker.

    Vous disposez désormais des connaissances
    nécessaires pour comprendre et administrer
    le stockage des applications conteneurisées.

---

**NdiayeTecSolutions — Formation Docker**

