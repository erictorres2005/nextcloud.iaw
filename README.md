# Despliegue de Nextcloud

Proyecto individual del módulo Implantación de Aplicaciones Web.

## Estado inicial

- VM: Ubuntu Server 26.04.1 LTS
- Hostname: eric-torres-srv
- Nginx activo en el puerto 80
- Apache activo en los puertos 443 y 8080
- MariaDB escucha en 127.0.0.1:3306
- PHP CLI 8.5.4
- Instantánea de VirtualBox creada antes de los cambios del proyecto

## Progreso

- Preparación e inventario inicial del servidor completados.

## Convivencia de Nginx y Apache

- Nginx conserva el puerto 80.
- Apache está activo en los puertos 443 y 8080.
- La escucha de Apache en el puerto 80 está deshabilitada para evitar el conflicto con Nginx.
- Se conservaron los Virtual Hosts existentes.

## Pendiente

- Instalar Nextcloud y preparar su Virtual Host HTTPS.

## Preparación de PHP

- PHP CLI 8.5.4.
- Módulo intl instalado y activo.
- Comprobados los módulos PHP de XML, GD, cURL, MySQL, mbstring y ZIP.

## Descarga de Nextcloud

- Versión instalada: 35.0.4.
- Archivo oficial descargado y SHA-256 verificado.
- Aplicación extraída en /var/www/nextcloud.
- Propietario asignado: www-data:www-data.

## Base de datos

- MariaDB 11.8.6.
- Base dedicada: nextcloud_iaw.
- Usuario limitado a nextcloud_iaw en localhost.
- Conexión comprobada desde el cliente MariaDB.
