### Elaborado por:
* 
*

# Resumen
*  Este escrito ofrece una guía datalla sobre la instalación y configuración de servidores de correos electrónicos utilizando Posftix y Dovecot en Centos Stream 09. Tambien se abordara la configuracon de firewalld y la instalación de otros paquetes esenciales para el correcto funcionamiento del correo electrónico, importancia de la copia de seguridad.  
# Introducción
* El correo electroico es una herramienta fundamental en todos los ambitos, ya que permite el intercambio de mensajes y archivos entre usuarios de una manera rápida y efectiva. Dos componentes esenciales para su funcionanmiento son: Postfix y Dovecot. Postfix es un MTA (Agente de transferencia de correo), responsable de aceptar los correos electrónicos entrante entre servidores o individuos utilizando SMTP. Por otro lado, Dovecot es un MDA (Agente de entrega de correo), recibe y entrega los mensajes de posftix a los buzones de correo de los usuarios, admite múltiples protocolos, como IMAP, POP3, LMTP. De esta manera, Postfix y Dovecot trabajan en conjunto, complementándose para proveer un servicio de correo electrónico completo y eficiente.

# Objetivos
## Objetivo General
* instalación y configuración de Posftix y Dovecot 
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


* Ingresamos dentro del paquete descargado de postfix 
```sh
cd /etc/postfix
```
![image](https://github.com/user-attachments/assets/eb62ecfc-5cd8-48ae-ac64-460613796a0f)







