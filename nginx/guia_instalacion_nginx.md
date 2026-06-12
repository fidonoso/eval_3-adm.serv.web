# Guía de Instalación de NGINX en Ubuntu (Última Versión)

Esta guía te permitirá instalar la última versión estable de NGINX en Ubuntu 22.04 LTS o 24.04 LTS utilizando el repositorio oficial de NGINX, garantindo acceso a las últimas funciones, rendimiento optimizado y parches de seguridad actuales.

---

## Requisitos Previos

- Sistema operativo: Ubuntu 22.04 LTS o Ubuntu 24.04 LTS
- Acceso a terminal con privilegios sudo
- Conexión a Internet

---

## Pasos de Instalación

### Paso 1: Actualizar Paquetes del Sistema

Antes de instalar cualquier repositorio nuevo, es fundamental sincronizar las bases de datos de software locales de Ubuntu para evitar conflictos de bibliotecas.

```bash
sudo apt update && sudo apt upgrade -y
```

**Nota:** La bandera `-y` asegura una actualización no interactiva adecuada para automatización en servidores remotos.

---

### Paso 2: Instalar Herramientas Auxiliares

Para registrar y autenticar correctamente el canal de distribución oficial de NGINX, necesitamos herramientas que nos permitan descargar llaves, validar certificados y configurar firmas.

```bash
sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring -y
```

Estas herramientas incluyen:
- **curl**: Para realizar solicitudes HTTP
- **gnupg2**: Para cifrado y firmas GPG
- **ca-certificates**: Para certificados de autoridad
- **lsb-release**: Para detectar la versión de Ubuntu
- **ubuntu-keyring**: Para evitar advertencias de procedencia

---

### Paso 3: Importar la Clave Oficial de NGINX

Para que tu sistema Ubuntu confíe en los paquetes creados por el equipo principal de NGINX, debes registrar su clave criptográfica GPG oficial en el almacén de seguridad local de APT.

```bash
curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null
```

**Explicación del comando:**
1. Descarga la clave pública desde nginx.org
2. Convierte la clave a formato binario (dearmor)
3. Guarda la clave en `/usr/share/keyrings/nginx-archive-keyring.gpg`

**Verificar la clave (opcional pero recomendado):**

```bash
gpg --dry-run --quiet --import --import-options import-show /usr/share/keyrings/nginx-archive-keyring.gpg
```

Deberías ver una salida similar a:
```
pub   rsa2048 2011-08-19 [SC] [caduca: 2027-05-24]
      573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62
uid                      nginx signing key <signing-key@nginx.com>
```

---

### Paso 4: Agregar el Repositorio de NGINX

Con la firma de confianza configurada, ahora añadiremos la dirección URL del repositorio oficial de NGINX. Este comando detecta automáticamente tu versión de Ubuntu.

```bash
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] http://nginx.org/packages/ubuntu $(lsb_release -cs) nginx" | sudo tee /etc/apt/sources.list.d/nginx.list
```

Este comando:
- Agrega el repositorio oficial de NGINX
- Utiliza la clave GPG importada anteriormente
- Detecta automáticamente tu versión de Ubuntu (noble, jammy o focal)
- Guarda la configuración en un archivo separado para mantener el sistema organizado

---

### Paso 5: Configurar Prioridad del Repositorio (Pinning)

Ubuntu cuenta con una versión de NGINX en su repositorio genérico. Para obligar a que el sistema prefiera SIEMPRE el canal oficial que acabamos de agregar, debemos definir una regla de prioridad alta (Pinning).

```bash
echo -e "Package: *\nPin: origin nginx.org\nPin: release o=nginx\nPin-Priority: 900\n" | sudo tee /etc/apt/preferences.d/99nginx
```

**Explicación:**
- Asigna una prioridad de 900 al origen nginx.org
- Garantiza que apt-get nunca sobrescriba tu instalación con paquetes de Ubuntu
- Esta técnica previene problemas silenciosos durante actualizaciones desatendidas

---

### Paso 6: Instalar NGINX

¡Ha llegado el momento! Primero actualizamos la lista de paquetes para que Ubuntu lea la nueva fuente de NGINX, y luego ejecutamos la instalación oficial.

```bash
sudo apt update && sudo apt install nginx -y
```

Durante este proceso verás cómo los paquetes se descargan desde el servidor oficial de NGINX.org.

---

### Paso 7: Verificar la Versión y Estado

Siempre debemos certificar que la versión de NGINX en ejecución proviene del canal oficial y que el proceso del sistema se encuentra activo sin errores.

**Verificar versión:**

```bash
nginx -v
```

Deberías ver algo como: `nginx version: nginx/1.26.1`

**Verificar estado del servicio:**

```bash
sudo systemctl status nginx
```

Deberías ver:
- **Active: active (running)**: El servicio está ejecutándose
- **Main PID**: El proceso maestro de NGINX

---

### Paso 8: Habilitar el Inicio Automático del Servicio

Para evitar que tu sitio web quede fuera de servicio ante cualquier reinicio del servidor, debes registrar NGINX en el inicio automático de Systemd.

```bash
sudo systemctl enable nginx && sudo systemctl start nginx
```

Este comando:
- `enable`: Registra NGINX para iniciar automáticamente tras cada reinicio
- `start`: Inicia NGINX inmediatamente

---

## Verificación Final

Después de completar la instalación, verifica que todo funcione correctamente:

```bash
nginx -v && sudo systemctl status nginx
```

Deberías ver:
- La versión instalada (1.26.x o superior)
- El servicio activa y escuchando en el puerto 80

---

## Información Adicional

### ¿Por qué usar el repositorio oficial?

1. **Versiones actualizadas**: Obtienes la última versión estable con soporte HTTP/3
2. **Seguridad**: Parches de seguridad disponibles más rápidamente
3. **Rendimiento**: Últimas optimizaciones del equipo de NGINX
4. **Características**: Acceso a funcionalidades nuevas antes que en los repositorios de Ubuntu

### Puertos y Servicios

- **Puerto 80**: HTTP (servidor web)
- **Puerto 443**: HTTPS (si se configura SSL/TLS)

### Archivos de Configuración

- `/etc/nginx/nginx.conf`: Archivo de configuración principal
- `/var/log/nginx/`: Directorio de registros (logs)

---

## Resolución de Problemas

### Si NGINX no inicia

```bash
sudo systemctl restart nginx
sudo journalctl -xe -u nginx
```

### Verificar configuración

```bash
sudo nginx -t
```

### Reinstalar si hay problemas

```bash
sudo apt remove --purge nginx nginx-common
sudo apt install nginx
```

---

## CréditOS

Basado en la lección interactiva de instalación profesional de NGINX en Ubuntu.