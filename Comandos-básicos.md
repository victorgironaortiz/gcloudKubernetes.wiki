#Google cloud commands y Kubectl
##1. Instalar Google cloud SDK

    curl https://sdk.cloud.google.com | bash

Reiniciamos el shell

    exec -l $SHELL

Iniciamos sesion en google cloud y seguimos las instrucciones que nos indica el sistema

    gcloud init

Recuerda configurar la zona del cluster, por ejemplo para zona europe-west1-c

    gcloud config set compute/zone europe-west1-c

##2. Instalar Kubectl
Primero ejecutamos la orden

    gcloud components update kubectl

Comprobamos toda nuestra configuración

    gcloud config list

##3. Vincular Kubectl con la cuenta gcloud

    gcloud container clusters get-credentials axa-assistance-liferay-poc

##4. Crear discos en google cloud
Para crear un disco en google cloud tan solo tendremos que invocar el siguiente comando:

    gcloud compute disks create --size 200GB mysql-disk

##5. Vincular cuenta google con kubectl

    gcloud container clusters get-credentials axa-assistance-liferay-poc

##6. Limpiar todas las imagenes inservibles de docker

    docker rmi $(docker images -q -f dangling=true)

##7. Forzar la parada de un POD que quede bloqueado

    kubectl delete pod --grace-period=0 nombredelpod

##8. Escalar el número de "pod" de un replication controller

    kubectl scale rc NAME --replicas=integer
