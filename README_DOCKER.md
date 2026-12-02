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