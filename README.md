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

Le proxy NGINX reçoit les requêtes HTTP au point d'entrée de la chaîne.

| Chemin demandé | Traitement |
| --- | --- |
| `/blocked` | Réponse 403 produite directement par NGINX |
| `/blocked/...` | Réponse 403 produite directement par NGINX |
| Autres chemins | Transmission à `haproxy-svc:80` |

Le refus intervient avant toute transmission à HAProxy.
Les requêtes autorisées conservent leur chemin et leurs paramètres,
notamment l'identifiant `?id=...`.

## Configuration du proxy NGINX

L'image utilisée est `nginx:1.31.11-alpine`.
NGINX permet de réaliser le reverse proxy, le filtrage simple par chemin
et la journalisation HTTP avec une configuration fournie par ConfigMap.

Les ressources utilisent le namespace `projet-http`.

| Fichier | Fonction |
| --- | --- |
| `k8s/nginx/configmap.yaml` | Configuration du proxy, filtrage et access logs |
| `k8s/nginx/deployment.yaml` | Déploiement d'un pod portant le label `role: proxy` |
| `k8s/nginx/service.yaml` | Service `proxy-svc`, NodePort 30080 vers le port 80 |

### Déploiement

Exécuter les commandes depuis la racine du dépôt, sur la machine
disposant de l'accès au cluster Kubernetes.

Le namespace `projet-http` et le Service `haproxy-svc` doivent exister.
NGINX résout le nom de ce Service au démarrage.

```bash
kubectl apply -f k8s/nginx/
kubectl rollout status deployment/proxy-filtrage -n projet-http --timeout=120s
kubectl exec -n projet-http deployment/proxy-filtrage -- nginx -t
```

Après une modification de la configuration, appliquer les fichiers
et redémarrer le Deployment :

```bash
kubectl apply -f k8s/nginx/
kubectl rollout restart deployment/proxy-filtrage -n projet-http
kubectl rollout status deployment/proxy-filtrage -n projet-http --timeout=120s
```

### Tests du proxy

Avec Minikube dans Ubuntu :

```bash
PROXY_URL="http://$(minikube ip):30080"
TEST_ID="nginx-$(date +%s%N)"
```

Envoyer une requête autorisée :

```bash
curl -i --max-time 10 "$PROXY_URL/?id=${TEST_ID}-ok"
```

Avec la chaîne complète opérationnelle, la réponse attendue est
HTTP 200 et le corps doit identifier WEB1 ou WEB2.

Envoyer une requête interdite :

```bash
curl -i --max-time 10 "$PROXY_URL/blocked?id=${TEST_ID}-bloque"
```

La réponse attendue est HTTP 403, produite par NGINX.

Vérifier également le blocage d'un sous-chemin :

```bash
curl -i --max-time 10 "$PROXY_URL/blocked/test?id=${TEST_ID}-sous-chemin"
```

La réponse attendue est HTTP 403.

### Access logs

Les access logs sont écrits sur stdout et sont accessibles avec
`kubectl logs`. Ils incluent l'identifiant, la requête complète,
le statut HTTP, la destination et le statut retourné en aval.

Afficher uniquement les lignes correspondant aux tests :

```bash
kubectl logs -n projet-http deployment/proxy-filtrage --since=5m | grep -F "$TEST_ID"
```

Pour un refus local, `status=403`, `upstream="-"` et
`upstream_status="-"` sont attendus.

Lors de la validation de la chaîne complète :
- l'identifiant autorisé doit apparaître dans les logs du proxy,
  de HAProxy et du serveur web sélectionné ;
- l'identifiant bloqué doit apparaître uniquement dans les logs du proxy ;
- une série de requêtes portant chacune un identifiant distinct doit
  montrer que WEB1 et WEB2 ont tous deux répondu.

Les courts extraits filtrés et les réponses HTTP seront présentés
dans le compte rendu.

### État de validation

Le filtrage et la transmission ont été vérifiés avec un serveur HTTP
NGINX temporaire derrière le Service `haproxy-svc`.

La validation finale reste à réaliser avec le véritable HAProxy
et les deux serveurs Apache. Le serveur temporaire ne constitue
pas une preuve du fonctionnement de la chaîne complète.

## Politique d'équilibrage

TBW

## Identifiants et répartition du groupe

TBW