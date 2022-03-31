### Télechargement du Nginx Ingress

A REMPLACER LE NAMESPACE

`kubectl create namespace NAMESPACE`

`helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx`

`helm install nginx-ingress ingress-nginx/ingress-nginx --namespace NAMESPACE --create-namespace --set controller.replicaCount=2 --set controller.nodeSelector."kubernetes\.io/os"=linux`

### Commandes pour kubernetes

`kubectl create -f NAMEFILE`

`kubectl delete -f NAMEFILE`

`kubectl apply -f NAMEFILE`

EXEMPLE:

`kubectl create -f ingress.yml`