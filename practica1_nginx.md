# Actividad 3.1 - Instalación y despliegue básico con Nginx Nativo
## Parte 1: preparar la máquina virtual
Captura de los comandos para preparar la Maquina Virtual
![alt](img/1.png)
Captura de las reglas de red añadidas a la Maquina Virtual
![alt](img/2.png)
Captura del comando para arrancar y conectarse por ssh a la Maquina Virtual
![alt](img/3.png)

## Parte 2: instalar Nginx
Captura de los comandos para la instalacion de Nginx
![alt](img/4.png)
![alt](img/5.png)
Captura de los comandos para comprobar el resultado sin configurar nada
![alt](img/6.png)
Captura de que Nginx funciona en el navegador del anfitrion
![alt](img/7.png)
Captura de la salida de hostname y whoami
![alt](img/15.png)

## Parte 3: dónde está cada cosa
Captura de los comandos para explorar lo que ha creado el paquete
![alt](img/8.png)
**Responde: ¿qué líneas de nginx.conf hacen que Nginx lea los sitios? ¿Qué usuario indica la directiva user, y cuál indicaba en la imagen de Docker?**
include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*;
La directiva user en la instalacion de Nginx fuera de Docker es ```bashuser www-data;```
Y cuando se instala en Docker es 
```docker user nginx;```

## Parte 4: el cortafuegos
Capturas de los comandos para comprobar el cortafuegos
![alt](img/9.png)
**En estos comandos uno comprueba el estado inicial y el otro los perfiles de aplicacion**
Capturas de los comandos para permitir SSH y activar el cortafuegos
![alt](img/10.png)
**El primer camando abre SSH, el segundo comando activa el cortafuegos y el tercer comando revisa las reglas detalladas**
Capturas para comprobar que el puerto 80 esta cerrado
Desde la Maquina Virtual
	![alt](img/11.png)
Desde en anfitrion
	![alt](img/12.png)
Captura de la apertura de los puertos
![alt](img/13.png)1
**El primer comando permite usar nginx y el otro sirve para mirar el estado del contafuegos**
Captura de la comprobacion de que funciona en el anfitrion
![alt](img/14.png)
Captura de la salida del comando ```bash ufw status verbose```
![alt](img/16.png)

## Parte 5: subir el sitio al servidor
Captura del comando para copiar el archivo zip del anfitrion a la Maquina Virtual
![alt](img/17.png)
Captura para comprobar que se ha copiado correctamente
![alt](img/18.png)
Captura de los comando necesarios para copiar el sitio a la ubicacion definitiva, ajustar el propietario y los permisos
![alt](img/19.png)

## Parte 6: crear y activar el sitio
Captura de como queda el archivo de configuracion despues de hacer ```bash sudo nano /etc/nginx/sites-available/sitio```
![alt](img/20.png)
Captura de los comandos para activar el sitio con un enlace, comprobar la configuracion y recargarla
![alt](img/21.png)
**Incidencia**
Al hacer el comando ```bash sudo nginx -t``` me da un warning ```bash nginx: [warn] conflicting server name "_" on 0.0.0.0:80, ignored```
Captura de los comandos para la desactivacion del sitio de Nginx por defecto
![alt](img/22.png)
![alt](img/23.png)
Captura de la comprobacion del codigo de esta y el tipo MIME de cada recurso en el anfitrion
![alt](img/24.png)
**Responde: ¿se ha borrado la configuración del sitio por defecto? ¿Cómo lo volverías a activar?**
No. Al ejecutar rm /etc/nginx/sites-enabled/default solo eliminaste el enlace simbólico; el archivo original sigue intacto en /etc/nginx/sites-available/default.
Recreando el enlace simbólico, validando la sintaxis y recargando el servicio:
Captura del listado de los sites-enabled
![alt](img/25.png)

## Parte 7: provocar errores y diagnosticarlos
Recargar frente a reiniciar. Elimina el punto y coma de la directiva root y prueba:
Captura del archivo de configuracion sin el ; despues de root
![alt](img/26.png)
Captura de las pruebas
![alt](img/27.png)
Captura del reinicio del servicio nginx
![alt](img/28.png)
Captura de la correcion del error del archivo de configuracion y reinicio del servicio 
![alt](img/29.png)
![alt](img/30.png)
Captura de los comandos para quitar los permisos de lectura de la hoja de estilos al resto de usuarios
![alt](img/31.png)
Captura del comando para restaurar los permisos
![alt](img/32.png)
Captura de los logs
![alt](img/33.png)
Captura de la configuracion de rotacion
![alt](img/34.png)

## Parte 8: reinicio de la máquina
Captura de reinicio de la maquina
![alt](img/35.png)
Captura de la comprobacion de que el sitio sigue funcionando sin hacer nada
![alt](img/36.png)
**Responde: ¿qué es lo que hace que Nginx vuelva a arrancar?**
El gestor de servicios systemd gracias a que el servicio está habilitado (enabled). Cuando instalaste el paquete en la Parte 2 (apt install nginx), el instalador de Ubuntu ejecutó automáticamente el equivalente a systemctl enable nginx. Esto crea un enlace simbólico en /etc/systemd/system/multi-user.target.wants/nginx.service que indica a systemd que debe lanzar el proceso maestro de Nginx cada vez que el sistema operativo alcanza el modo multiusuario durante el arranque.

## Parte 9: comparar con los contenedores
| Aspecto | Instalación nativa | Contenedor (Docker) |
| :--- | :--- | :--- |
| **Orden de instalación** | `sudo apt update && sudo apt install -y nginx` | `docker pull nginx` |
| **Versión de Nginx instalada y quién decide cuál es** | La versión empaquetada en los repositorios de Ubuntu; la decide el equipo mantenedor de la distribución. | La versión de la etiqueta elegida la decides tú. |
| **Arrancar, detener y recargar** | `sudo systemctl start nginx` `sudo systemctl stop nginx` `sudo systemctl reload nginx` | `docker start <contenedor>` `docker stop <contenedor>` `docker exec <contenedor> nginx -s reload` |
| **Arranque automático con el sistema** | Lo gestiona `systemd` mediante el servicio habilitado. | Política de reinicio al crear el contenedor, junto con el servicio `docker` habilitado. |
| **Archivo de configuración del sitio** | `/etc/nginx/sites-available/sitio` enlazado simbólicamente en `/etc/nginx/sites-enabled/sitio`. | `/etc/nginx/conf.d/default.conf`. |
| **Raíz de documentos** | `/var/www/html/` (por defecto) o `/var/www/sitio/`. | `/usr/share/nginx/html/` |
| **Usuario de los procesos trabajadores** | `www-data` | `nginx` |
| **Ubicación de los logs** | Archivos en `/var/log/nginx/` , rotados por `logrotate`. | Salida estándar (`stdout` / `stderr`) del contenedor, consultables con `docker logs <contenedor>`. |
| **Cómo se abre el puerto** | Añadiendo una regla explícita en el cortafuegos del sistema (`sudo ufw allow 'Nginx HTTP'`). | Publicando el puerto al arrancar el contenedor (`-p 8080:80`), que crea reglas en `iptables` saltándose UFW. |
| **Cómo se actualiza a una versión nueva** | `sudo apt update && sudo apt upgrade nginx` (dentro de las versiones soportadas por esa edición de Ubuntu). | Descargando la nueva etiqueta (`docker pull nginx:<tag>`), borrando el contenedor viejo y creando uno nuevo con los mismos volúmenes. |
| **Cómo se deja todo como estaba** | `sudo apt purge -y nginx && sudo apt autoremove -y`, borrando manualmente `/var/www/sitio` y la regla de UFW. | `docker rm -f <contenedor>` (y `docker rmi nginx` si se quiere borrar la imagen); el sistema anfitrión queda limpio. |