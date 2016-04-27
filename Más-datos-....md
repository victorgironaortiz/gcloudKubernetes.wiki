Victor


Buscar en Drive

Drive
.
Ruta de carpeta
Mi unidad
AXA
Docker
Datos de instalacion
NUEVO 
Carpetas y vistas
Mi unidad
Compartido conmigo
Google Fotos
Reciente
Destacado
Papelera
Obtener Drive para PC
7 GB de 17 GB utilizados
Adquirir más almacenamiento
Nombre
Propietario
Última modificación
Tamaño del archivo

01creacionimagenesdocker.md
yo
4 feb. 2016
4 KB

02googlecloudkubectl.md
yo
16 feb. 2016
1 KB

GUIKUBERNETES.md
yo
19 feb. 2016
675 bytes

install-java7-ubuntu.md
yo
4 feb. 2016
256 bytes

tareajenkins.md
yo
5 feb. 2016
1 KB
Texto
GUIKUBERNETES.md
Detalles
Actividad
EL MES PASADO

Has compartido un elemento
4 mar.
Texto
GUIKUBERNETES.md

Puede editar
José Manuel Rodríguez Moreno
ANTERIORMENTE ESTE AÑO

Has editado un elemento
StackEdit • 19 feb.
Texto
GUIKUBERNETES.md

Hascreado y compartido un elemento en
StackEdit • 9 feb.
Carpeta de Google Drive
Datos de instalacion
Texto
GUIKUBERNETES.md

Puede editar
Jorge Poveda Coma

Puede editar
Oriol Rius
Se ha anulado la selección de todos los elementos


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



Url para entrar al servicio

    /api/v1/proxy/namespaces/default/services/fabric8/kubernetes/namespace/default/overview