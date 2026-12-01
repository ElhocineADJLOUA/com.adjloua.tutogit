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