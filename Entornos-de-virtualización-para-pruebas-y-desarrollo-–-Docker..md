# **Entornos de virtualización para pruebas y desarrollo**
## ¿Qué son los Entornos de virtualización para pruebas y desarrollo?
Los entornos virtualización son unas tecnologías que permiten crear servicios de TI útiles, con recursos que están tradicionalmente vinculados al hardware, está adopción generalizada de la virtualización ayudó a reducir la dependencia de un solo proveedor y constituyó la base del cloud computing.

![image](https://github.com/user-attachments/assets/e7aed117-e20b-4cd3-a7c5-bd091a3d9764)

## ¿Cómo funciona los Entornos de virtualización para pruebas y desarrollo?
El software denominado hipervisor separa los recursos físicos de los entornos virtuales que los necesitan, los hipervisores pueden controlar un sistema operativo o instalarse directamente en el hardware, los recursos se dividen según las necesidades, desde el entorno físico hasta los numerosos entornos virtuales, los usuarios interactúan con la informática y la ponen en funcionamiento dentro del entorno virtual cuando el entorno virtual se está ejecutando, y un usuario o programa emite una instrucción que requiere recursos adicionales del entorno físico, el hipervisor transmite la solicitud al sistema físico y almacena los cambios en la caché.

![image](https://github.com/user-attachments/assets/5457afa2-95a1-4b1c-83b6-2e08ddb8b470)

## Las ventajas de los Entornos de virtualización para pruebas y desarrollo
- Ahorro de costos. 
- Migración de aplicaciones más rápida.
- Entornos eficientes. 

![image](https://github.com/user-attachments/assets/0f76f7f0-c28c-4cc4-b3ad-b0481aac9df7)

## Tipos de Entornos de virtualización para pruebas y desarrollo

Virtualización de los datos: Los datos que se encuentran distribuidos en varias ubicaciones pueden consolidarse en una sola fuente. 

![image](https://github.com/user-attachments/assets/e18ad8fa-a80c-4a95-aa35-6bb0dc153be0)

Virtualización de escritorios: posibilita que un administrador central o una herramienta de administración automatizada implementen entornos simulados de escritorio en cientos de máquinas físicas al mismo tiempo.

![image](https://github.com/user-attachments/assets/37124e4c-a9e1-4636-a122-04cbe9592778)

Virtualización de servidor: Los servidores son computadoras diseñadas para procesar un gran volumen de tareas específicas de forma muy efectiva para que otras computadoras puedan ejecutar otros procesos. 

![image](https://github.com/user-attachments/assets/6ff2dc33-5b2e-4924-899c-732bf1343168)

Virtualización de los sistemas operativos: Es una forma útil de ejecutar los entornos de Linux y Windows de manera paralela. 

![image](https://github.com/user-attachments/assets/a19cdbc6-deb5-4af5-829f-7163a5b547d9)

Virtualización de las funciones de red:La virtualización de las funciones de red separa las funciones clave de una red para distribuirlas entre los entornos. 

![image](https://github.com/user-attachments/assets/0952ec4d-6bf7-4511-bb79-d27d836a6c26)
# **Docker**
## ¿Qué es Docker?
Docker es un servicio de virtualización, que se puede desplegar en local o en la nube, que permite gestionar contenedores virtuales. 

![image](https://github.com/user-attachments/assets/78486256-2e7b-4079-81fd-455e762a2dd3)

## Ventajas de usar Docker
Docker simplifica enormemente arrancar aplicaciones pre-configuradas, estas imágenes se pueden distribuir de forma local o de forma pública en Internet en unas plataformas web llamadas registros o registry, éstas suelen aceptar parámetros en forma de variables de entorno, que permiten adaptar la aplicación según el entorno.

![image](https://github.com/user-attachments/assets/25d2316b-7958-4bf8-8d5e-f4f9ed5de9e1)

# Principios de funcionamiento de Docker

Imágenes: Son plantillas inmutables que contienen el sistema de archivos y la configuración necesaria para ejecutar una aplicación.

![image](https://github.com/user-attachments/assets/029e52fe-c6ea-428e-a4f7-55714dbffdfe)

Contenedores: Instancias ejecutables de imágenes, que incluyen la aplicación y sus dependencias.

![image](https://github.com/user-attachments/assets/8757c881-7583-45ee-bf5e-19eec385d7dc)

Docker Engine: Es el motor de Docker que permite la creación, ejecución y gestión de contenedores.

![image](https://github.com/user-attachments/assets/d781e12c-81ca-4aeb-8d67-215c2e5af359)

Docker Hub: Un repositorio en la nube donde los usuarios pueden almacenar y compartir imágenes de Docker.

![image](https://github.com/user-attachments/assets/912ab2cd-6db5-4f97-9ce5-36b88f16fb41)}

## Herramientas Docker
Docker Swarm y Docker Compose son dos herramientas oficiales de Docker que están disponibles para orquestar conjuntos de contenedores.

![image](https://github.com/user-attachments/assets/df5f874b-300c-4d8b-bdad-5c22fb899680) 
![image](https://github.com/user-attachments/assets/eaf2e0ed-de2c-4d07-ae30-448a5aae159b)

## ¿Cómo funciona Docker?
Los contenedores que se ejecutan comparten el mismo núcleo de Linux, lo que los hace más ligeros que las máquinas virtuales, los contenedores en ejecución están aislados unos de otros y solo tienen acceso a una cantidad limitada de recursos del sistema.

![image](https://github.com/user-attachments/assets/cc4307ae-1e72-4334-a1b8-963b6abafc9d)

# **Bibliografía**
https://www.redhat.com/es/topics/virtualization/what-is-virtualization

https://www.arsys.es/blog/entornos-desarrollo-virtualizacion

https://www.ionos.com/es-us/digitalguide/servidores/know-how/que-es-docker/

https://www.arteco-consulting.com/articulos/tutorial-docker/

https://www.redhat.com/es/topics/containers/what-is-docker

https://www.arsys.es/blog/docker-ventajas-contenedores