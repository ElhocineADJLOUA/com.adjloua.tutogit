# Commandes DOCKER

## Créer et lancer un conteneur
```bash
docker run <nom de l\'image>
```

## Lister les conteurs
```bash
docker ps
```
```bash
docker container ps
```

### Lister tous les conteneurs

```bash
docker ps -a
```

```bash
docker container ps -a
```
## Lister les images

```bash
docker image ls
```
```bash
docker images
```
## Supprimer un ou des conteneurs

```bash
docker rm <id du contairner> 
```

```bash
docker container rm <id du contairner> 
```

## Supprimer une image

```bash
docker image rm <id de l\'image> 
```

```bash
docker rmi <id de l\'image> 
```

## lancer un conteneur et intéragir

```bash
docker run -it  <nom de l\'image> 
```
## Lancer un conteneur et le supprimer automatiquement 

```bash
docker run -it --rm <nom de l\'image>
```
Exemple :

```bash
docker run --rm -it ubuntu:24.10
```

Détail de chaque option

- docker run : télécharge l'image ubuntu:24.10 si elle n'est pas déjà présente en local, crée un nouveau conteneur et le démarre immédiatement.

- --rm : supprime automatiquement le conteneur dès que vous le quittez (exit), afin de ne pas laisser de conteneurs arrêtés sur votre machine.

- -it : combine -i (garde l'entrée standard ouverte pour taper des commandes) et -t (alloue un terminal interactif), ce qui vous donne l'invite de commande root@...:/#.

- ubuntu:24.10 : désigne l'image officielle Ubuntu 24.10 (oracular) comme système de base du conteneur.


## Redémarrer un conteneur

```bash
docker start <id conteneur>
```
## Arréter un conteneur

```bash
docker stop <id conteneur>
```

## Entrer et interagir dans un conteneur qui est déjà démarré

```bash
docker exec -it  <id conteneur> bash
```

Redémarrer et interagir dans un conteneur en ligne de commande

```bash
docker start -ai <id conteneur>
```

## Volumes

### Mappé

 ```bash
 docker run -it --rm -v <dossier local>:<dossier conteneur> <image>
 ```

 ### Managé

Créer un volume 

 ```bash
 docker volume create <nom du volume>
 ```
Lister les volumes

 ```bash
 docker volume ls
 ```

Supprimer un volume

 ```bash
 docker volume rm <nom du volume>
 ```

 Lier un volume managé

 ```bash
 docker run -it --rm <nom volume>:<dossier conteneur> <image>
```

Information du volume

```bash
docker volume inspect <nom du volume>
```
## Réseau
### Mapper des ports
Pour mapper le port entre la machine locale et le conteneur pour le serveur NGINX : -p 
Port de la Machine locale : 9000
Saparateur : ":"
Porte de conteneur : 80


```bash
docker run  --rm -p <port local>:<port conteneur> <image>
```

```bash
docker run  --rm -p 9000:80 nginx
```

### Commandes bash pour tester les réseaux

Installer ping et ip

```bash
apt update && apt install -y iputils-ping iproute2
```

Afficher les adresses IP

```bash
ip -c a
```

Communiquer avec une machine

```bash
ping 172.17.0.3
```
### Lister les réseaux

```bash
docker network ls
```

### Isoler un conteneur

```bash
docker run --rm -it --network=none <image>
```


### Créer un réseau bridge

```bash
docker network create --driver=bridge <nom du réseau> 
```

## Créer un conteneur et le connecter au meme temps (un réseau frtuis)

```bash
 docker run -it --rm --network=<nom du réseau> --name=<nom du conteneur> <image>
```
Exemple

```bash
 docker run -it --rm --network=fruits --name=pomme celtak/ubuntu-ping-ip
```

### Créer et ensuite connecter

Créer le conteur 

```bash
docker run -it --rm --name=<nom du conteneur> <image>
```
Exemple
```bash
docker run -it --rm --name=poivron celtak/ubuntu-ping-ip
```

Connecter le conteneur

```bash
docker network connect <nom du réseau> <nom du conteneur> 
```

Exemple

```bash
docker network connect legumes poivron 
```

### Lister tous les conteneurs d'un réseau

```bash
docker network inspect <nom du réseau>
```

### Déconnecter les conteneurs d'un réseau

```bash
docker disconnect inspect <nom du réseau> <nom du conteneur>
```
## DOcker file

### Construire une image

```bash
docker build -t <image> .
```

### Ajouter l'image au Dockerhub

```bash
Docker tag <image> <repository du hub>
Docker push <repository du hub>
```
## Compose.yml

### Compose.yml simple

```docker
services :
    <nom du service>:
        image: <image de base>
        container_name: <nom du coneteur>
```

### lancer le compose.yml

```bash
docker compose up
```
Lancer en arriere-plan : 

```bash
docker compose up -d
```

### Intéragir avec le conteneur

```docker
services :
    <nom du service>:
        image: <image de base>
        container_name: <nom du coneteur>
        stdin_open: true
        tty: true
```

Ensuite utiliser la commande suivante :

```bash
docker exec -it <id ou le nom du conteneur> bash
```

### Arréter les conteneurs 

```bash
docker compose stop 
```

### Supprimer les conteneurs

```bash
docker compose rm 
```

### Volume mappé

```docker
services :
    <nom du service>:
        image: <image de base>
        container_name: <nom du coneteur>
        stdin_open: true
        tty: true
        volumes:
            - <chemin du dossier local>:<chemin du dossier dans le conteneur>
```

### Volume managé

```docker
services :
    <nom du service>:
        image: <image de base>
        container_name: <nom du coneteur>
        stdin_open: true
        tty: true
        volumes:
            - <nom du volume>:<chemin du dossier dans le conteneur>
volumes:
    <nom du volume>:
```

### Réseau

Tous les conteneurs du compose.yml sont automatiquement connecté à un réseau.

#### Réseau personnalisé 

```docker
services :
    <nom du service 1>:
        image: <image de base>
        container_name: <nom du coneteur 1>
        stdin_open: true
        tty: true
        networks:
            - <nom du reseau>
            
    <nom du service 2>:
        image: <image de base>
        container_name: <nom du coneteur 2>
        stdin_open: true
        tty: true
        networks:
            - <nom du reseau>
networks:
    <nom du reseau>:
        driver: <type du réseau>
```
