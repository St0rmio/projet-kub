# Projet Réseaux virtuels Kubernetes

[Sujet du projet](./sujet.pdf)

## Lancement

```sh
minikube start
kubectl get nodes   # attendre Ready
kubectl create namespace projet-http
```

## Logiciels

- Filtrage HTTP / Proxy : `nginx:1.31.11-alpine`
- Equilibrage de charge : `haproxy:3.5.0-alpine`
- Serveurs web : `2.4.72-alpine`

## Règles de filtrage

TBW

## Politique d'équilibrage

TBW

## Identifiants et répartition du groupe

TBW