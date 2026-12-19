# Full Cycle Docker Challenge

Desafio Full Cycle utilizando Go e Docker.

## Objetivo

Criar uma imagem Docker com menos de 2 MB que imprima:

Full Cycle Rocks!!

## Tecnologias

- Go
- Docker
- Docker Hub
- Multi-stage Build
- Scratch

## Imagem Docker

https://hub.docker.com/r/seu-usuario/fullcycle

## Baixar a imagem

docker pull seu-usuario/fullcycle:latest

## Executar

docker run seu-usuario/fullcycle:latest

## Saída esperada

Full Cycle Rocks!!

## Construção local

docker build -t fullcycle .

## Verificar tamanho

docker image ls fullcycle
