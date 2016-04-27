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
01creacionimagenesdocker.md
Detalles
Actividad
EL MES PASADO

Has compartido un elemento
4 mar.
Texto
01creacionimagenesdocker.md

Puede editar
José Manuel Rodríguez Moreno
ANTERIORMENTE ESTE AÑO

Has editado un elemento
StackEdit • 4 feb.
Texto
01creacionimagenesdocker.md

Has cambiado el nombre de un elemento
4 feb.
Texto
01creacionimagenesdocker.md
Configuracion maquina LINUX.md

Has movido un elemento a
4 feb.
Carpeta de Google Drive
Datos de instalacion
Texto
Configuracion maquina LINUX.md

Has cambiado el nombre de un elemento
4 feb.
Texto
Configuracion maquina LINUX.md
Configuracion maquina LINUX

Has movido un elemento a
4 feb.
Carpeta de Google Drive
AXA
Texto
Configuracion maquina LINUX

Has creado un elemento en
StackEdit • 4 feb.
Carpeta de Google Drive
Mi unidad
Texto
Configuracion maquina LINUX
Se ha anulado la selección de todos los elementos


#Creación de una máquina docker con Liferay
##1. Mysql
###1.1 Creación del disco persistente con docker
Asumiendo que vamos a almacenar los datos de nuestra base de datos mysql en este caso sobre el directorio /dockerVolumes/mysqldata_1/

    sudo docker create --name mysqldata_1 -v /dockerVolumes/mysqldata_1/:/var/lib/mysql busybox

###1.2. Lanzamiento de VM con disco persistente mapeado
Asumiendo que usaremos una imagen precreada con mysql 5.5 la sintaxis sería la siguiente.

    sudo docker run -t --name mysql_1 -e MYSQL_ROOT_PASSWORD=secret --volumes-from mysqldata_1 --publish 0.0.0.0:3306:3306 -d mysql:5.5
##2. Liferay
###2.1. Creación del disco persistente con docker
La acción es análoga a la descrita en el apartado 1.1

    sudo docker create --name liferaydata_1 -v /dockerVolumes/liferaydata_1/:/opt/liferay-portal/data busybox

###2.2. Creación de la VM de Liferay 
Haremos básicamente uso del siguiente Dockerfile asumiendo que en /resources ya tendremos cargados todos los archivos referenciados en el código

    ## Pull base image.
    ##########BEGIN BASE SYSTEM
    FROM ubuntu:14.04
    
    #Enable docker proxy
    ENV http_proxy http://10.0.2.15:8888/
    ENV https_proxy http://10.0.2.15:8888/
    
    
    # Install.
    RUN \
      sed -i 's/# \(.*multiverse$\)/\1/g' /etc/apt/sources.list && \
      apt-get update && \
      apt-get -y upgrade && \
      apt-get install -y build-essential && \
      apt-get install -y software-properties-common && \
      apt-get install -y byobu curl git htop man unzip vim wget && \
      rm -rf /var/lib/apt/lists/*
    
    # Install Java.
    #RUN \
    #  echo oracle-java7-installer shared/accepted-oracle-license-v1-1 select true | debconf-set-selections && \
    #  add-apt-repository -y ppa:webupd8team/java && \
    #  apt-get update && \
    #  apt-get install -y oracle-java7-installer && \
    #  rm -rf /var/lib/apt/lists/* && \
    #  rm -rf /var/cache/oracle-jdk7-installer
    
    ADD resources/jdk-7u80-linux-x64.gz /usr/lib/jvm/jdk-7u80-linux-x64.gz
    RUN ls /usr/lib/jvm/jdk-7u80-linux-x64.gz
    #RUN tar -xvf /usr/lib/jvm/jdk-7u80-linux-x64.gz
    
    # Define commonly used JAVA_HOME variable
    ENV JAVA_HOME /usr/lib/jvm/jdk-7u80-linux-x64.gz/jdk1.7.0_80
    
    ########END BASE SYSTEM
    
    # Download and install liferay
    ##We add zip file
    ADD resources/liferay-sp11.zip /opt/liferay-sp11.zip
    ##We unzip
    RUN unzip /opt/liferay-sp11.zip -d /opt
    RUN rm /opt/liferay-sp11.zip
    
    #symbolic link
    RUN ln -s /opt/liferay-portal-6.2-ee-sp11 /opt/liferay-portal
    RUN ln -s /opt/liferay-portal/tomcat-7.0.42 /opt/liferay-portal/tomcat
    
    #Add config files
    ADD resources/mysql.jar /opt/liferay-portal/tomcat/lib/ext/mysql.jar
    RUN rm /opt/liferay-portal/tomcat/webapps/ROOT/WEB-INF/lib/ehcache.jar
    ADD resources/ehcache.jar /opt/liferay-portal/tomcat/webapps/ROOT/WEB-INF/lib/ehcacheUpdated.jar
    ADD resources/portal-ext.properties /opt/liferay-portal/portal-ext.properties
    ADD resources/license-dev.xml /opt/liferay-portal/deploy/license-dev.xml
    ADD resources/axa-ecom-core-layouttpl-6.2.10.1.war /opt/liferay-portal/deploy/axa-ecom-core-layouttpl-6.2.10.1.war
    ADD resources/axa-ecom-core-theme-6.2.10.4.war /opt/liferay-portal/deploy/axa-ecom-core-theme-6.2.10.4.war
    
    #Portlets to be deployed
    ADD resources/basicPOC-portlet-6.2.0.1.war /opt/liferay-portal/deploy/basicPOC-portlet-6.2.0.1.war
    
    # Liferay data will be stored in a separate data volume
    VOLUME /opt/liferay-portal/data
    
    # Expose port 8080
    EXPOSE 8080
    
    # Execute liferay
    ENTRYPOINT ["/opt/liferay-portal/tomcat/bin/catalina.sh"]
    CMD ["run"]


Una vez creada la máquina ejecutamos el siguiente comando para crear la imagen docker

    sudo docker build -t liferay liferay/


###2.3. Arranque de la máquina liferay
Haremos uso del comando

    sudo docker run --name liferay_1 -it -v /tmp/deploy:/opt/liferay-portal/deploy --volumes-from liferaydata_1 --link mysql_1:mysql --publish 0.0.0.0:808:8080 -d liferay




