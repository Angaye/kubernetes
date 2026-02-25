## 1. Déploiement de l'Image Docker
Nous avons créé un déploiement basé sur une image personnalisée stockée sur Docker Hub.

```
kubectl create deployment kubernetes-angaye --image=angaye/kubernetes:1
```
Pour vérifier le contenu interne du conteneur en mode interactif :
```
kubectl exec -it [NOM_DU_POD] -- /bin/bash
ls      # Liste le contenu
exit    # Sortie du conteneur
```
## 2. Scaling
L'un des avantages de Kubernetes est la capacité à multiplier les instances (répliques).

```
kubectl scale --replicas=2 deployment/kubernetes-angaye
```
Observation : Nous sommes passés de 1 à 2 Pods actifs, garantissant une meilleure disponibilité

## 3. Exposition via Services (NodePort & LoadBalancer)
Étape A : Service NodePort
Exposition initiale sur un port statique du nœud

```
kubectl expose deployment kubernetes-angaye --type=NodePort --port=8080
```
Étape B : Service LoadBalancer (Recommandé)
Pour passer au type LoadBalancer, nous avons dû supprimer le service précédent.

```
kubectl delete service kubernetes-angaye
kubectl expose deployment kubernetes-angaye --type=LoadBalancer --port=8080
```
Accès : Sur Docker Desktop, l'accès se fait via http://localhost:8080. Contrairement à Minikube, il n'est pas nécessaire d'utiliser la commande minikube service --url
## 4. Gestion du Cycle de Vie (Version 2) 
Build & Push : docker build -t angaye/kubernetes:2 . puis docker push angaye/kubernetes:2.

```kubectl set image deployment/kubernetes-angaye kubernetes=angaye/kubernetes:2
kubectl rollout history deployment/kubernetes-angaye # Voir les versions 1 et 2
```