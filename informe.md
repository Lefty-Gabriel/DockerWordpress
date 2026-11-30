# Práctica: Despliegue de WordPress y MySQL con Docker Compose

**Estudiante:** Gabriel Campoverde

## 1. Título

Despliegue local de WordPress y MySQL con Docker Compose y verificación de la persistencia de datos.

## 2. Tiempo de duración

60 minutos.

## 3. Fundamentos

Docker permite ejecutar una aplicación y sus dependencias dentro de contenedores. Una imagen contiene los archivos y las instrucciones necesarios para iniciar un servicio. Un contenedor es una instancia creada a partir de esa imagen. En esta práctica se utilizaron dos contenedores con funciones diferentes. WordPress proporciona la interfaz web y el panel para administrar el sitio y publicar entradas. MySQL almacena información como el texto de las publicaciones y la configuración del sitio. Separar estos servicios permite identificar qué parte atiende al navegador y qué parte guarda los datos que usa la aplicación.

Docker Compose permite declarar los servicios en un archivo YAML y administrarlos juntos. El archivo define las imágenes, los parámetros de conexión, la red y los volúmenes. Ambos servicios comparten una red de tipo *bridge*. Dentro de ella, WordPress encuentra a la base de datos por el nombre de servicio `mysql` y se conecta al puerto TCP 3306. Desde Windows, el navegador usa `127.0.0.1:8080`, que Compose dirige al puerto 80 de WordPress. MySQL no publica su puerto hacia Windows. La configuración incluye una comprobación de salud que ejecuta una consulta sencilla en MySQL. WordPress espera a que esta comprobación sea favorable antes de iniciar (Docker, s. f.-b, s. f.-c).

<img src="img/01-topologia.png" width="760" alt="Navegador, contenedores WordPress y MySQL, red bridge y volúmenes">

*Figura 1. Comunicación entre el navegador, WordPress y MySQL. Elaboración propia.*

Los volúmenes con nombre permiten conservar datos fuera del ciclo de vida de cada contenedor. El volumen `mysql_data` se monta en `/var/lib/mysql` y guarda los archivos de la base de datos. El volumen `wordpress_data` se monta en `/var/www/html` y conserva, entre otros archivos, los elementos multimedia cargados desde el panel. Una entrada que contiene texto e imagen permite comprobar ambas partes: el texto proviene de la información guardada en la base de datos y el archivo multimedia se sirve desde el almacenamiento de WordPress (Docker, s. f.-d; Docker Official Images, s. f.).

Para verificar la persistencia se publicó una entrada de prueba y se retiraron los contenedores con `docker compose down`, sin la opción `-v`. Después, `docker compose up -d` volvió a crear los servicios y a montar los volúmenes existentes. Al abrir el sitio de nuevo, se comprobó que la entrada conservaba el texto y la imagen. Esta prueba se limita a una recreación local de contenedores. No verifica la recuperación ante la pérdida de los volúmenes (Docker, s. f.-a).

<img src="img/02-persistencia.png" width="760" alt="Los volúmenes permanecen después de docker compose down y se montan en los nuevos contenedores">

*Figura 2. Conservación de los volúmenes durante la recreación. Elaboración propia.*

## 4. Conocimientos previos

- Uso básico de la consola CMD de Windows y navegación entre directorios.
- Diferencia entre imagen, contenedor, red y volumen en Docker.
- Sintaxis básica de YAML y nociones de conexión de una aplicación con una base de datos.
- Navegación web y uso básico de un panel de administración.

## 5. Objetivos a alcanzar

- Configurar y desplegar WordPress y MySQL como servicios de Docker Compose.
- Establecer comunicación entre los servicios mediante una red compartida y acceder a WordPress desde el navegador.
- Completar la instalación inicial y publicar una entrada con texto e imagen.
- Comprobar que la entrada y su imagen se conservan después de retirar y recrear los contenedores.

## 6. Equipo necesario

- Computador con Windows, Docker Desktop iniciado y consola CMD.
- Docker Engine 28.3.2 y Docker Compose v2.38.2-desktop.1.
- Navegador web, editor de texto y conexión para descargar las imágenes de los contenedores.

## 7. Material de apoyo

- Consigna de la actividad: *Despliegue de WordPress y MySQL mediante Docker Compose*.
- [Plantilla del informe de prácticas](https://github.com/maguaman2/informe-tendencias/blob/main/informe.md).
- Documentación oficial de Docker Compose sobre redes, orden de inicio y volúmenes; documentación de la imagen oficial de WordPress.

## 8. Procedimiento

**Paso 1. Verificar las versiones.** Se abrió CMD en la carpeta de la práctica y se consultaron las versiones de Docker y Compose.

```cmd
docker --version
docker compose version
```

<img src="img/03-versiones.png" width="760" alt="Consola con versiones de Docker y Docker Compose">

*Figura 3. Versiones empleadas en la práctica.*

**Paso 2. Configurar y validar el proyecto.** Se creó `docker-compose.yml` con las imágenes `mysql:8.4` y `wordpress:php8.3-apache`. Se configuró la base de datos y un usuario de aplicación en MySQL, y se usaron los valores de conexión correspondientes en WordPress. Ambos servicios se vincularon a `wordpress_net` y se asignó un volumen a cada uno. Se verificó el YAML con el comando siguiente, que no mostró mensajes de error. No se reproducen las credenciales en el informe.

```cmd
docker compose config --quiet
```

<img src="img/04-validacion.png" width="760" alt="Validación silenciosa de docker-compose.yml en CMD">

*Figura 4. Validación del archivo de configuración.*

**Paso 3. Iniciar los servicios.** Se levantaron los contenedores en segundo plano y se revisó su estado. MySQL apareció saludable y WordPress quedó accesible a través del puerto local 8080.

```cmd
docker compose up -d
docker compose ps
```

<img src="img/05-servicios.png" width="800" alt="Estado inicial de MySQL y WordPress en Docker Compose">

*Figura 5. Servicios en ejecución.*

**Paso 4. Instalar WordPress.** Se abrió `http://127.0.0.1:8080`, se completó el asistente de instalación y se ingresó al escritorio de administración de WordPress.

<img src="img/06-panel.png" width="760" alt="Escritorio de administración de WordPress después de la instalación">

*Figura 6. Acceso al escritorio de WordPress.*

**Paso 5. Inspeccionar la red y el almacenamiento.** Se consultó la red para confirmar que ambos contenedores estaban conectados y se inspeccionaron los dos volúmenes del proyecto.

```cmd
docker network inspect practica-wordpress_wordpress_net
docker volume inspect practica-wordpress_mysql_data practica-wordpress_wordpress_data
```

<img src="img/07-red.png" width="760" alt="Inspección de la red bridge con los dos contenedores conectados">

*Figura 7. Inspección de la red compartida.*

<img src="img/08-volumenes.png" width="800" alt="Inspección de los volúmenes mysql_data y wordpress_data">

*Figura 8. Inspección de los volúmenes de datos.*

**Paso 6. Publicar una entrada de prueba.** Desde el panel, se publicó la entrada «Persistencia de datos» con una línea de texto y una imagen.

<img src="img/09-entrada.png" width="650" alt="Título y texto de la entrada de prueba; contenido gráfico cubierto para publicación">

*Figura 9. Entrada de prueba. El contenido de la imagen se cubrió en la copia del informe.*

**Paso 7. Recrear los contenedores y comprobar la persistencia.** Se retiraron los contenedores y la red sin eliminar los volúmenes. Se levantaron nuevamente los servicios, se verificó su estado y se volvió a abrir la entrada desde el navegador. El texto y la imagen seguían disponibles.

```cmd
docker compose down
docker compose up -d
docker compose ps
```

<img src="img/10-recreacion.png" width="800" alt="Salida de Docker Compose al retirar y recrear los servicios">

*Figura 10. Retiro y recreación de los contenedores.*

## 9. Resultados esperados

Se esperaba que WordPress cargara desde el navegador, pudiera guardar contenido en MySQL y conservara los datos al recrear los servicios. Se observó lo siguiente:

- El sitio abrió en `127.0.0.1:8080` y fue posible entrar al escritorio de WordPress.
- La inspección mostró ambos contenedores en la red del proyecto y dos volúmenes separados.
- Después de ejecutar `down` y `up -d`, el estado de Compose volvió a mostrar ambos servicios en ejecución. Al consultar la entrada «Persistencia de datos», se conservaban su texto y su imagen.

<img src="img/11-entrada-detalle.png" width="650" alt="Detalle del título y texto de la entrada usados como evidencia de persistencia; contenido gráfico cubierto">

*Figura 11. Vista de la entrada usada para documentar la persistencia. El contenido de la imagen se cubrió para esta copia.*

## 10. Bibliografía

- Docker. (s. f.-a). *docker compose down*. Docker Docs. https://docs.docker.com/reference/cli/docker/compose/down/
- Docker. (s. f.-b). *Control startup and shutdown order in Compose*. Docker Docs. https://docs.docker.com/compose/how-tos/startup-order/
- Docker. (s. f.-c). *Networking in Compose*. Docker Docs. https://docs.docker.com/compose/how-tos/networking/
- Docker. (s. f.-d). *Volumes*. Docker Docs. https://docs.docker.com/engine/storage/volumes/
- Docker Official Images. (s. f.). *WordPress*. Docker Hub. https://hub.docker.com/_/wordpress
