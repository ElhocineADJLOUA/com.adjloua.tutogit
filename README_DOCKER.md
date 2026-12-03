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
docker images ls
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
 docker run -it --rm <dossier local>:<dossier conteneur> <image>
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
## Mapper des ports
Pour mapper le port entre la machine locale et le conteneur pour le serveur NGINX : -p 
Port de la Machine locale : 9000
Saparateur : ":"
Porte de conteneur : 80

```bash
docker run  --rm -p 9000:80 nginx
```

# Conteneurs connectés (deux conteneurs)

## Creation et l'initialisation d'un conteneur temporaire (avec suppression aprés l'exit)

```bash
docker run --rm -it ubuntu:24.10
```

Détail de chaque option

- docker run : télécharge l'image ubuntu:24.10 si elle n'est pas déjà présente en local, crée un nouveau conteneur et le démarre immédiatement.

- --rm : supprime automatiquement le conteneur dès que vous le quittez (exit), afin de ne pas laisser de conteneurs arrêtés sur votre machine.

- -it : combine -i (garde l'entrée standard ouverte pour taper des commandes) et -t (alloue un terminal interactif), ce qui vous donne l'invite de commande root@...:/#.

- ubuntu:24.10 : désigne l'image officielle Ubuntu 24.10 (oracular) comme système de base du conteneur.

```bash
docker run  --rm -it ubuntu:24.10 
```
## Les actions à faire dans le conteneur
Mise à jour de dépot 

```bash
apt update
```

Installer un paquet PING 
    recevoir l'ip d'une machine

```bash
apt install -y iputils-ping
```
```bash
ping -h
```

Installer un paquet ROUTE

```bash
apt install -y iproute2
```
```bash
ip -h
```
Récuperer l'IP de la machine

```bash
ip -c a
```
Communiquer avec une machine

```bash
ping 172.17.0.3
```