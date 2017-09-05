# 1. Pré-Requisitos
## 1.1. Docker
* Faça o download do Docker CE no [site oficial](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#install-from-a-package).

## 1.2. Docker Compose
* Faça o download e instalação do Docker Compose seguindo as instruções do [site oficial](https://docs.docker.com/compose/install/#master-builds).

# 2. Utilização
## 2.1. Como "Baixar" Uma Imagem
```
docker pull imagemDesejada
```

## 2.2. Como Listar Imagens Existentes (localmente)
```
docker images
```

## 2.3. Como Excluir Imagens
```
docker rmi -f idDaimagem
```

## 2.4. Como Subir o Container
```
docker build . 
```

## 2.5. Como Listar Containers
```
docker ps
```

## 2.6. Como Excluir Containers
```
docker rm -f idDoContainer
```
