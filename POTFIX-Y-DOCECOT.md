### Elaborado por:
* 
*

# Resumen
*  Este escrito ofrece una guía datalla sobre la instalación y configuración de servidores de correos electrónicos utilizando Posftix y Dovecot en Centos Stream 09. Tambien se abordara la configuracon de firewalld y la instalación de otros paquetes esenciales para el correcto funcionamiento del correo electrónico, importancia de la copia de seguridad.  
# Introducción
* El correo electrónico es una herramienta fundamental en todos los ámbitos, ya que permite el intercambio de mensajes y archivos entre usuarios de una manera rápida y efectiva. Dos componentes esenciales para su funcionanmiento son: Postfix y Dovecot. Postfix es un MTA (Agente de transferencia de correo), responsable de aceptar los correos electrónicos entrante entre servidores o individuos utilizando SMTP. Por otro lado, Dovecot es un MDA (Agente de entrega de correo), sste se encarga de gestionar el correo saliente y enviarlo al servidor de destino, admite múltiples protocolos, como IMAP, POP3, LMTP. De esta manera, Postfix y Dovecot trabajan en conjunto, complementándose para proveer un servicio de correo electrónico completo y eficiente.

# Objetivos
## Objetivo General
* Instalación y configuración de Posftix Dovecot dos servidores clave de correo electronico 
## Objetivos Específicos
* 
*
# Desarrollo:
## Instalación de paquetes necesarios

* Como primer paso vamos instalar 3 paquetes fundamentales para el servicio de Emails, en este caso Postfix, Dovecot y nael
en nuestra maquina virtual de centos 9 Ejecutamos los siguiente comandos: 

```sh
sudo yum -y install postfix
```
![Captura de pantalla 2025-01-19 202524](https://github.com/user-attachments/assets/dc391587-cb30-470c-8da2-11d309b5f6de)

```sh
sudo yum -y install dovecot
```
![Captura de pantalla 2025-01-19 202600](https://github.com/user-attachments/assets/2f39194a-a2c7-47d4-8d06-5d18cd803b16)
316fc705e18)

```sh
sudo yum -y install s-nail
```
![Captura de pantalla 2025-01-19 203100](https://github.com/user-attachments/assets/66d9f3d0-c904-4665-ad33-75d03c747049)

* Para verificar que los paquetes se hayan instalado correctamente y ver la ruta de instalción ponemos el siguiente comando 
 
```sh
whitch potfix
```
![image](https://github.com/user-attachments/assets/c1b0cd30-85d0-46b9-b566-0ec25b27f14e)


```sh
whitch dovecot
```
![image](https://github.com/user-attachments/assets/c0485327-a6c6-45a6-bdcb-0b143cd0daa1)


```sh
whitch s-nail
```
![image](https://github.com/user-attachments/assets/f2ff5bdd-ae78-41ca-a04c-f318f5aa61ca)


* Ingresamos dentro del paquete descargado de postfix y realizamos un ls 
```sh
cd /etc/postfix
```
![image](https://github.com/user-attachments/assets/eb62ecfc-5cd8-48ae-ac64-460613796a0f)

```sh
ls
```

![Captura de pantalla 2025-01-19 204149](https://github.com/user-attachments/assets/ec7ea83d-ae88-41c5-bbd8-5f359f1945d0)

* Cabe mencionar que editar y modificar los archivos y configuraciones, requiere ciertos permisos del sistema, por ello es recomendable ingresar con el superusuario para no tener incovenientes.

```sh
su -
```
![Captura de pantalla 2025-01-19 204442](https://github.com/user-attachments/assets/279c8d23-5160-4b95-ae52-0186eeea59c9)

* Una vez dentro del superusuario, entramos al paquete que descargamos de postfix

```sh
cd /etc/potfix
```

![Captura de pantalla 2025-01-19 204638](https://github.com/user-attachments/assets/07c0869b-00de-4f46-aa1c-f747d779d3bf)

## Copia de seguridad
* Creamos una copia de seguridad del archivo main.cf y al nuevo lo denominamos main.cf.orig, esto es fundamental ya que en caso de que tengamos algun fallo en el sistema, podemos recuperar la información con la copia de seguridad.
```sh
cp main.cf main.cf.orig
```

![Captura de pantalla 2025-01-19 204620](https://github.com/user-attachments/assets/878d8012-ca3f-43a6-a32f-93b97b8cf14e)

## Configuración mediante Vim 

* Para configurar y editar el archivo principal de postfix usamos el comando vim, mediante este comando:

```sh
vim main.cf
```
![Captura de pantalla 2025-01-19 213225](https://github.com/user-attachments/assets/3cabe6e4-4581-47b6-b377-f997bc28b61a)

* Una vez dentro decomentamos la lína 95 y le agregamos el nombre del dominio en este caso dnieves
```sh
myhostname = dnieves 
```
![Captura de pantalla 2025-01-19 204946](https://github.com/user-attachments/assets/61d82fed-83dc-4d60-bafe-562e9ce25d16)

* Editamos la línea   borramos el numeral y ponemos el nombre del dominio, el cual es el centos9 org
```sh
myhostname = dnieves 
```
![image](https://github.com/user-attachments/assets/725d9ba9-7f60-4d2e-8014-e9992c6eb1ad)

* Borramos el numeral de la lína 

```sh
myorigin = $mdomain
```

![Captura de pantalla 2025-01-19 205813](https://github.com/user-attachments/assets/2e34e27e-0b20-40c3-906a-d3eac5c2d768)

* Descomentamos la línea 23 y nos quedaria así 

```sh
inet_protocols = ipv4
```
![Captura de pantalla 2025-01-19 205843](https://github.com/user-attachments/assets/620033cf-daa4-472a-bca3-a8f8bd5509a4)

* En la línea 12 borramos el numeral 
```sh
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
```
![Captura de pantalla 2025-01-19 210044](https://github.com/user-attachments/assets/051cd508-c3ba-4204-b1a2-ec4b9242954c)

En la sección 12 eliminams el numeral y ubicamos la dirección IP de nuestro servidor junto con su maen mi caso es  192.168.100.20 y dirección de eternet, el cual es 127 
 
```sh

```






