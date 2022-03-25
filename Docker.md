## Docker/Build

VARIABLES A REMPLACER PAR VOUS

NAME :  projet-identity-api

VERSION: v1

ACCOUNT: rodrigo95


***

Docker BUILD

`docker build -t NAME:VERSION -f PATHDOCKERFILE .`

Docker TAG

`docker tag NAME:VERSION ACCOUNT/NAME:VERSION`

Docker PUSH

`docker push rodrigo95/NAME:VERSION`


***

EXEMPLES
 
`docker build -t projet-identity-api:v1 -f Web/Dockerfile .`

`docker tag projet-identity-api:v1 rodrigo95/projet-identity-api:v1`

`docker push rodrigo95/projet-identity-api:v1`

