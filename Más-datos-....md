#Acceso a graphic UI 
##1. Obtener password para proyecto
Ejecutaremos 

    gcloud container clusters list

En el resultado usamos el valor del campo "NAME" de nuestro cluster para obtener su clave:

    gcloud container clusters describe NAME | egrep "password"

Obtenemos la URL de nuestro entorno gráfico. El usuario en nuestro navegador será admin y el password el obtenido en el paso anterior.

    kubectl cluster-info

Usamos la URL obtenida en la linea KubeUI

Para instalar fabric8 seguir datos: http://fabric8.io/guide/getStarted/gke.html

`kc create -f http://central.maven.org/maven2/io/fabric8/apps/console-kubernetes/2.2.104/console-kubernetes-2.2.104-kubernetes.json`



Url para entrar al servicio

    /api/v1/proxy/namespaces/default/services/fabric8/kubernetes/namespace/default/overview


