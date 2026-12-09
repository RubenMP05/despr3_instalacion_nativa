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
