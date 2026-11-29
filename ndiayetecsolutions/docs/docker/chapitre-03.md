
# Chapitre 03 - Gestion des images et des conteneurs Docker

## 1. Objectifs du chapitre

Ce chapitre présente les commandes fondamentales
permettant de gérer les images et les conteneurs Docker.

À la fin de ce chapitre, nous serons capables de :

- Comprendre la différence entre une image et un conteneur.
- Rechercher et télécharger des images Docker.
- Lister et inspecter les images.
- Créer et exécuter des conteneurs.
- Utiliser les modes interactif et détaché.
- Gérer le cycle de vie des conteneurs.
- Consulter les journaux des conteneurs.
- Exécuter des commandes dans un conteneur.
- Supprimer les images et les conteneurs.

## Prérequis

- Un serveur Linux.
- Docker Engine installé et opérationnel.
- Un accès à Internet pour télécharger les images.




## 2. Comprendre les images et les conteneurs Docker

### 2.1 Qu'est-ce qu'une image Docker ?

Une image Docker est un modèle en lecture seule
contenant les éléments nécessaires à l'exécution
d'une application :

- Code de l'application.
- Bibliothèques et dépendances.
- Fichiers de configuration.
- Outils système nécessaires.
- Instructions de démarrage.

### 2.2 Qu'est-ce qu'un conteneur Docker ?

Un conteneur est une instance d'une image Docker
disposant d'un environnement d'exécution isolé
et d'une couche accessible en écriture.

Une même image peut servir à créer plusieurs
conteneurs indépendants.

```mermaid
graph TD
    A["Image nginx:latest"] --> B["Conteneur web-01"]
    A --> C["Conteneur web-02"]
    A --> D["Conteneur web-03"]
```

### 2.3 Différence entre une image et un conteneur

| Caractéristique | Image | Conteneur |
|---|---|---|
| Nature | Modèle | Instance d'une image |
| Stockage | Lecture seule | Couche accessible en écriture |
| Exécution | Non | Peut être démarré ou arrêté |
| Réutilisable | Oui | Oui |
| Consultation | `docker images` | `docker ps -a` |

### 2.4 Manipulation pratique

Afficher les images disponibles :

```bash
docker images
```

Afficher les conteneurs en cours d'exécution :

```bash
docker ps
```

Afficher tous les conteneurs :

```bash
docker ps -a
```

!!! note "À retenir"
    Une image est un modèle permettant de créer
    des conteneurs. Un conteneur est une instance
    de cette image.





## 3. Rechercher des images sur Docker Hub

Docker Hub est un registre d'images Docker permettant
de rechercher, télécharger et partager des images.

Site officiel : [Docker Hub](https://hub.docker.com)

### 3.1 Rechercher une image

```bash
docker search nginx
```

| Colonne | Description |
|---|---|
| NAME | Nom de l'image ou du dépôt. |
| DESCRIPTION | Description de l'image. |
| STARS | Nombre d'étoiles attribuées. |
| OFFICIAL | Indique une image officielle Docker. |

### 3.2 Rechercher uniquement les images officielles

```bash
docker search --filter is-official=true nginx
```

### 3.3 Rechercher les images populaires

```bash
docker search --filter stars=100 nginx
```

### 3.4 Limiter le nombre de résultats

```bash
docker search --limit 5 nginx
```

!!! tip "Bonne pratique"
    Privilégier les images officielles, régulièrement
    maintenues et provenant de sources de confiance.
    La popularité d'une image ne garantit pas sa sécurité.



## 4. Télécharger des images Docker

### 4.1 Télécharger une image

La commande `docker pull` permet de télécharger
une image depuis un registre Docker.

```bash
docker pull nginx
```

Sans tag précisé, Docker utilise le tag `latest`.

### 4.2 Télécharger une image avec un tag spécifique

```bash
docker pull nginx:alpine
```

La variante `alpine` repose sur Alpine Linux,
une distribution Linux légère.

### 4.3 Comprendre les tags

Syntaxe générale :

```bash
docker pull IMAGE:TAG
```

Un tag permet d'identifier une version ou une
variante d'une image Docker.

| Image | Description |
|---|---|
| `nginx:latest` | Version désignée par défaut. |
| `nginx:alpine` | Variante basée sur Alpine Linux. |
| `nginx:1.28` | Branche de version spécifique. |
| `debian:13` | Debian 13. |

```mermaid
graph TD
    A["Docker Hub - nginx"] --> B["nginx:latest"]
    A --> C["nginx:alpine"]
    A --> D["nginx:1.28"]
```

!!! warning "Attention au tag latest"
    Le tag `latest` ne garantit pas que l'image
    correspond à la version la plus récente.

!!! tip "Bonne pratique"
    En production, privilégier une version précise
    ou un digest SHA256 pour garantir la reproductibilité
    des déploiements.

### 4.4 Vérification des images téléchargées

```bash
docker images
```

Cette commande permet de vérifier la présence
des images téléchargées localement.




## 5. Lister et inspecter les images Docker

### 5.1 Lister les images

```bash
docker images
docker image ls
```

| Colonne | Description |
|---|---|
| IMAGE | Nom et tag de l'image. |
| ID | Identifiant de l'image. |
| DISK USAGE | Espace disque associé à l'image. |
| CONTENT SIZE | Taille du contenu compressé. |
| EXTRA | Informations complémentaires (U : image utilisée). |

Afficher uniquement les identifiants :

```bash
docker images -q
```

Filtrer les images par nom :

```bash
docker images nginx
```

### 5.2 Inspecter une image

La commande `docker image inspect` permet de consulter
les métadonnées d'une image au format JSON.

```bash
docker image inspect nginx:alpine
```

Extraire des informations spécifiques :

```bash
# Architecture
docker image inspect nginx:alpine --format '{{.Architecture}}'

# Système d'exploitation
docker image inspect nginx:alpine --format '{{.Os}}'

# Ports déclarés
docker image inspect nginx:alpine --format '{{json .Config.ExposedPorts}}'

# Commande de démarrage
docker image inspect nginx:alpine --format '{{json .Config.Cmd}}'
```

!!! note "Ports déclarés"
    Un port déclaré dans une image n'est pas
    automatiquement publié sur le serveur hôte.

### 5.3 Consulter l'historique d'une image

```bash
docker history nginx:alpine
```

| Colonne | Description |
|---|---|
| IMAGE | Identifiant associé à l'étape, si disponible. |
| CREATED | Date de création. |
| CREATED BY | Instruction de construction. |
| SIZE | Taille associée à l'étape. |
| COMMENT | Commentaire éventuel. |

!!! tip "Bonne pratique"
    Inspecter une image permet de connaître sa
    configuration avant de créer un conteneur.




## 6. Créer et exécuter des conteneurs Docker

### 6.1 Différence entre create, start et run

| Commande | Description |
|---|---|
| `docker create` | Créer un conteneur sans le démarrer. |
| `docker start` | Démarrer un conteneur existant. |
| `docker run` | Créer et démarrer un nouveau conteneur. |

```mermaid
graph TD
    A["Image nginx:alpine"] -->|docker create| B["Conteneur - Created"]
    B -->|docker start| C["Conteneur - Running"]
    A -->|docker run| C
```

### 6.2 Créer un conteneur sans le démarrer

```bash
docker create --name web-01 nginx:alpine
docker ps -a
```

Le conteneur est créé avec l'état `Created`.

### 6.3 Démarrer un conteneur existant

```bash
docker start web-01
docker ps
```

Le conteneur est désormais en cours d'exécution.

### 6.4 Créer et démarrer un conteneur directement

```bash
docker run -d --name web-02 nginx:alpine
docker ps
```

| Option | Description |
|---|---|
| `-d` | Exécution en arrière-plan. |
| `--name` | Attribution d'un nom au conteneur. |

!!! note "À retenir"
    La commande `docker run` crée un nouveau conteneur,
    tandis que `docker start` démarre un conteneur existant.

!!! info "Accessibilité réseau"
    Les conteneurs Nginx sont démarrés, mais leurs ports
    ne sont pas encore publiés sur le serveur hôte.
    La publication des ports sera abordée ultérieurement.




## 7. Comprendre les modes interactif et détaché

| Option | Description |
|---|---|
| `-i` | Maintient l'entrée standard ouverte. |
| `-t` | Alloue un pseudo-terminal. |
| `-it` | Permet une utilisation interactive. |
| `-d` | Exécute le conteneur en arrière-plan. |

### 7.1 Mode interactif

```bash
docker run -it --name alpine-01 alpine sh
```
Résultat de mode interactif 
```
root@docker-lab:~# docker run -it --name alpine-01 alpine sh
/ #
```

Exécuter des commandes dans le conteneur :

```bash
hostname
cat /etc/os-release
pwd
ls /
```

Quitter le conteneur :

```bash
exit
```

Vérifier son état :

```bash
docker ps -a
```

Le conteneur s'arrête lorsque son processus
principal se termine.

### 7.2 Mode détaché

```bash
docker run -d --name web-03 nginx:alpine
docker ps
```
Résultat mode détaché: le conteneur tourne en arrière plan
```
root@docker-lab:~# docker run -d --name web-03 nginx:alpine
6e8eb149d50c5d8cdaf7a9efbaa73af12e317b54f773a72bb22f4c01ca8ab9f5
root@docker-lab:~#
```
Le conteneur fonctionne en arrière-plan.

### 7.3 Comparaison des deux modes

```mermaid
graph TD
    A["docker run"] --> B["Mode interactif -it"]
    A --> C["Mode détaché -d"]
    B --> D["Terminal attaché au conteneur"]
    C --> E["Exécution en arrière-plan"]
```

| Caractéristique | Mode interactif | Mode détaché |
|---|---|---|
| Option | `-it` | `-d` |
| Terminal | Attaché | Disponible |
| Usage courant | Tests et administration | Services et applications |

!!! note "À retenir"
    Un conteneur reste actif tant que son processus
    principal est en cours d'exécution, quel que soit
    le mode utilisé.




## 8. Gérer le cycle de vie des conteneurs

### 8.1 Arrêter un conteneur

```bash
docker stop web-01
docker ps -a
```

La commande `docker stop` demande un arrêt propre
du conteneur.

### 8.2 Démarrer un conteneur arrêté

```bash
docker start web-01
docker ps
```

### 8.3 Redémarrer un conteneur

```bash
docker restart web-02
docker ps
```

Le conteneur conserve son identifiant et sa configuration.

### 8.4 Mettre un conteneur en pause

```bash
docker pause web-03
docker ps
```

Les processus du conteneur sont temporairement suspendus.

### 8.5 Reprendre un conteneur

```bash
docker unpause web-03
docker ps
```

### 8.6 Forcer l'arrêt d'un conteneur

```bash
docker kill web-03
docker ps -a
```

!!! warning "Arrêt forcé"
    La commande `docker kill` envoie par défaut le signal
    SIGKILL. Il est préférable d'utiliser `docker stop`
    pour permettre un arrêt propre de l'application.



### 8.7 Cycle de vie d'un conteneur

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 80, "rankSpacing": 100, "curve": "basis"}}}%%
flowchart LR
    A["Created"] -->|start| B["Running"]
    B -->|pause| C["Paused"]
    C -->|unpause| B
    B -->|stop / kill| D["Exited"]
    D -->|start| B
    B -->|restart| B

    classDef created fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef running fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef paused fill:#fef3c7,stroke:#d97706,color:#92400e
    classDef exited fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A created
    class B running
    class C paused
    class D exited
```

### 8.8 Récapitulatif des commandes

| Commande | Description |
|---|---|
| `docker create` | Créer un conteneur. |
| `docker run` | Créer et démarrer un conteneur. |
| `docker start` | Démarrer un conteneur existant. |
| `docker stop` | Demander un arrêt propre. |
| `docker restart` | Redémarrer un conteneur. |
| `docker pause` | Suspendre les processus. |
| `docker unpause` | Reprendre les processus. |
| `docker kill` | Forcer l'arrêt par défaut. |

### 8.9 Principaux états

| État | Description |
|---|---|
| Created | Conteneur créé mais non démarré. |
| Running | Conteneur en cours d'exécution. |
| Paused | Processus temporairement suspendus. |
| Exited | Conteneur arrêté. |
| Restarting | Conteneur en cours de redémarrage. |
| Dead | Conteneur dans un état défaillant. |




## 9. Consulter les logs des conteneurs Docker

La commande `docker logs` permet de consulter les
messages écrits sur les sorties standard (STDOUT)
et d'erreur (STDERR) d'un conteneur.

### 9.1 Afficher les logs

```bash
docker logs web-01
```

### 9.2 Afficher les dernières lignes

```bash
docker logs --tail 5 web-01
```

### 9.3 Afficher les logs en temps réel

```bash
docker logs -f web-01
```

Utiliser `Ctrl+C` pour quitter la consultation
sans arrêter le conteneur.

### 9.4 Afficher les horodatages

```bash
docker logs -t web-01
```

### 9.5 Filtrer les logs par période

```bash
# Logs des dix dernières minutes
docker logs --since 10m web-01

# Logs antérieurs aux cinq dernières minutes
docker logs --until 5m web-01
```

### 9.6 Combiner plusieurs options

```bash
docker logs -f -t --tail 10 web-01
```

### 9.7 Fonctionnement des logs

```mermaid
flowchart LR
    A["Application"] --> B["STDOUT"]
    A --> C["STDERR"]
    B --> D["Pilote de journalisation"]
    C --> D
    D --> E["docker logs"]

    classDef app fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef stdout fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef stderr fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef driver fill:#fef3c7,stroke:#d97706,color:#92400e

    class A app
    class B,E stdout
    class C stderr
    class D driver
```

### 9.8 Récapitulatif des options

| Option | Description |
|---|---|
| `-f`, `--follow` | Suivre les logs en temps réel. |
| `-t`, `--timestamps` | Afficher les horodatages. |
| `--tail` | Limiter le nombre de lignes. |
| `--since` | Afficher les logs depuis une date ou une durée. |
| `--until` | Afficher les logs jusqu'à une date ou une durée. |

!!! note "Journalisation"
    La disponibilité des logs dépend du pilote de
    journalisation configuré.

!!! tip "Bonne pratique"
    Consulter les logs est une étape essentielle
    du diagnostic d'un conteneur en erreur.




## 10. Exécuter des commandes dans un conteneur

### 10.1 Exécuter une commande

La commande `docker exec` permet d'exécuter un nouveau
processus dans un conteneur en cours d'exécution.

```bash
docker exec web-01 hostname
docker exec web-01 nginx -v
docker exec web-01 nginx -t
docker exec web-01 ps aux
```

### 10.2 Accéder au shell d'un conteneur

```bash
docker exec -it web-01 sh
```

Exécuter des commandes dans le conteneur :

```bash
hostname
cat /etc/os-release
ls /etc/nginx/
cat /etc/nginx/conf.d/default.conf
wget -qO- http://localhost
```

Quitter le shell :

```bash
exit
```

Vérifier que le conteneur reste actif :

```bash
docker ps
```

!!! note "À retenir"
    Quitter un shell ouvert avec `docker exec`
    n'arrête pas le processus principal du conteneur.

### 10.3 Utiliser docker attach

La commande `docker attach` permet de se rattacher
aux flux du processus principal d'un conteneur.

```bash
docker start alpine-01
docker attach alpine-01
```

Pour se détacher sans arrêter le conteneur,
utiliser `Ctrl+P` puis `Ctrl+Q`.

### 10.4 Différence entre exec et attach

```mermaid
flowchart LR
    A["docker exec"] --> B["Nouveau processus"]
    C["docker attach"] --> D["Processus principal"]

    classDef command fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef process fill:#dcfce7,stroke:#16a34a,color:#166534

    class A,C command
    class B,D process
```

| Caractéristique | docker exec | docker attach |
|---|---|---|
| Nouveau processus | Oui | Non |
| Usage | Administration et diagnostic | Interaction avec le processus principal |
| Sortie | Généralement sans arrêt du conteneur | Risque d'arrêt du conteneur |

!!! tip "Bonne pratique"
    Privilégier `docker exec` pour administrer
    ou diagnostiquer un conteneur actif.




## 11. Supprimer les conteneurs et les images Docker

### 11.1 Supprimer un conteneur arrêté

```bash
docker stop web-03
docker rm web-03
docker ps -a
```

### 11.2 Supprimer un conteneur actif

```bash
docker rm web-02
```

Docker refuse normalement la suppression
d'un conteneur actif.

Pour forcer sa suppression :

```bash
docker rm -f web-02
```

!!! warning "Suppression forcée"
    L'option `-f` force l'arrêt et la suppression
    du conteneur. Privilégier un arrêt propre
    avant la suppression.

### 11.3 Suppression automatique d'un conteneur

```bash
docker run --rm --name test-auto alpine echo "Formation Docker"
docker ps -a
```

L'option `--rm` supprime automatiquement le
conteneur après son arrêt.

### 11.4 Supprimer une image

```bash
docker rmi nginx:latest
docker images
```

Les commandes `docker rmi` et `docker image rm`
sont équivalentes.

### 11.5 Supprimer une image utilisée

```bash
docker rmi nginx:alpine
```

Docker refuse normalement la suppression d'une
image référencée par un conteneur.

```mermaid
flowchart LR
    A["Image Docker"] --> B["Conteneur existant"]
    B --> C["Suppression de l'image refusée"]

    classDef image fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef container fill:#dcfce7,stroke:#16a34a,color:#166534
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A image
    class B container
    class C error
```

### 11.6 Nettoyer les ressources inutilisées

| Commande | Description |
|---|---|
| `docker container prune` | Supprimer les conteneurs arrêtés. |
| `docker image prune` | Supprimer les images dangling. |
| `docker image prune -a` | Supprimer les images inutilisées. |
| `docker system prune` | Nettoyer plusieurs types de ressources inutilisées. |

Consulter l'utilisation du stockage Docker :

```bash
docker system df
```

!!! danger "Attention"
    La suppression d'un conteneur entraîne la perte
    des données présentes dans sa couche inscriptible.

    Vérifier les ressources avant d'exécuter
    une commande de nettoyage.




## 13. Conclusion

Ce chapitre a permis d'acquérir les compétences
fondamentales nécessaires à la gestion des images
et des conteneurs Docker.

Les principales notions abordées sont :

- La recherche et le téléchargement des images.
- L'inspection des images Docker.
- La création et l'exécution des conteneurs.
- La gestion du cycle de vie des conteneurs.
- La consultation des logs.
- L'exécution de commandes dans un conteneur.
- La suppression des ressources Docker.

Le prochain chapitre sera consacré à la gestion
du réseau Docker et à la communication entre
les conteneurs.

