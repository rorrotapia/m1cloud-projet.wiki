### Télechargement du Nginx Ingress

`kubectl create namespace my-ingress`

`helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx`

`helm install nginx-ingress ingress-nginx/ingress-nginx --namespace pressto --create-namespace --set controller.replicaCount=2 --set controller.nodeSelector."kubernetes\.io/os"=linux`

### Commandes pour kubernetes

`kubectl create -f NAMEFILE`

`kubectl delete -f NAMEFILE`

`kubectl apply -f NAMEFILE`

EXEMPLE:

`kubectl create -f ingress.yml`