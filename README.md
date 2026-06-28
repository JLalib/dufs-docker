# Cómo instalar Dufs en Docker - Servidor de archivos ligero y rápido

## Dufs en Docker: Servidor de archivos ultraligero en 2.5MB RAM

Servidor HTTP minimalista escrito en Rust. Subida/descarga, búsqueda, WebDAV, autenticación granular. Perfecto para homelabs, Raspberry Pi, VPS baratos. 30 segundos para estar corriendo.

## ¿Qué es Dufs?

Dufs es un servidor de archivos ultraligero escrito en Rust que proporciona acceso rápido a tus datos sin toda la complejidad de aplicaciones como Nextcloud o Seafile. Es perfecto si solo necesitas compartir archivos de forma segura sin instalar una suite completa de colaboración.

En Docker: Dufs corre como un solo contenedor que sirve una carpeta del host via HTTP/WebDAV. Sin base de datos, sin dependencias pesadas, solo 2.5MB de RAM.

Ventaja principal: Minimalismo extremo. Si Nextcloud es un camión, Dufs es una bicicleta. Rápido, eficiente, y hace exactamente lo que necesitas sin overhead.

## Características principales

### Ultraligero
2.5MB RAM. Rust compilado. Sin dependencies pesadas.

### Subida de archivos
Drag-and-drop web. Upload y delete con permisos.

### Descarga de carpetas
Descarga directorios completos como ZIP automáticamente.

### Búsqueda integrada
Busca archivos rápidamente en la estructura.

### WebDAV
Monta carpetas como disco en Windows/Mac/Linux.

### Autenticación granular
Usuario y contraseña por ruta. Control acceso total.

### Serving estático
Sirve sitios web estáticos, SPAs, documentación.

### HTTPS/TLS
Soporte nativo para certificados SSL/TLS.

### CORS habilitado
Para acceso desde navegadores cross-origin.

### Compresión
Comprime respuestas automáticamente.

### Renderizado de índices
Auto-serve index.html en carpetas.

### UI personalizable
Plain HTML/JS/CSS. Fácil de customizar.

## Requisitos del sistema

- Docker instalado
- 64 MB - 512 MB de RAM (es así de ligero)
- Espacio disco según archivos que quieras servir
- Puerto 5000 por defecto (configurable)
- CPU mínimo (cualquiera funciona)

Perfecto para: Raspberry Pi, VPS $5, contenedores limitados, clusters Kubernetes.

## Instalación con Docker

### Opción 1: Docker Run (30 segundos)

```bash
docker run -d \
 --name dufs \
 -p 5000:5000 \
 -v /mnt/data:/data \
 --restart unless-stopped \
 sigoden/dufs:latest /data -A
```

### Opción 2: Docker Compose (Recomendado)

```bash
cat > docker-compose.yml << 'EOF'
version: '3.8'

services:
  dufs:
    image: sigoden/dufs:latest
    container_name: dufs
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - /mnt/data:/data
    command: /data -A
EOF

docker compose up -d
```

### Acceder

Abre http://localhost:5000

## Configuración con autenticación

### Básico: Usuario simple

```yaml
command: /data -A -a admin:admin
```

### Múltiples usuarios con permisos diferentes

```yaml
command: |
  /data
  -a admin:admin@/:rw
  -a user:pass@/:r
  -a viewer:view123@/public:r
```

Desglose:
- `admin:admin@/:rw` - Usuario admin, contraseña admin, acceso /data (rw = lectura+escritura)
- `user:pass@/:r` - Usuario user, contraseña pass, acceso solo lectura (/data)
- `viewer:view123@/public:r` - Usuario viewer, solo acceso a carpeta /public en lectura

### Ocultar archivos/carpetas

```yaml
command: |
  /data -A
  --hidden tmp
  --hidden '*.log'
  --hidden '*.lock'
```

### Con archivo de configuración

```yaml
volumes:
  - /mnt/data:/data
  - ./dufs.yaml:/etc/dufs.yaml
command: -C /etc/dufs.yaml
```

Archivo `dufs.yaml`:
```yaml
serve-path: /data
bind: 0.0.0.0
port: 5000
allow-upload: true
allow-delete: true
allow-search: true
allow-archive: true
render-index: true
auth:
  - admin:admin@/:rw
  - user:pass@/:r
```

## Primeros pasos

### 1. Acceder a la interfaz web
- Abre http://localhost:5000
- Verás lista de archivos en la carpeta /data
- Sin autenticación, acceso completo (porque usamos -A)

### 2. Subir archivos
- Click en botón "Upload" o arrastra archivos
- Selecciona uno o múltiples archivos
- Se suben automáticamente

### 3. Descargar carpetas como ZIP
- Click en una carpeta
- Botón "Download" descarga como ZIP

### 4. Buscar archivos
- Usa barra de búsqueda arriba
- Busca por nombre de archivo

### 5. Usar WebDAV (montar como disco)
Windows:
```cmd
net use Z: http://localhost:5000/data /persistent:yes
```
Mac/Linux:
```bash
sudo mount -t davfs http://localhost:5000/data /mnt/dufs
```

## Casos de uso
- Compartir archivos internos: Equipo accede a carpeta compartida sin Nextcloud overhead
- Respaldos ligeros: Servidor backup ultraligero en Raspberry Pi
- Servidor estático: Sirve sitios web HTML estáticos rápidamente
- Transferencia rápida: Upload/download sin UI compleja
- WebDAV remoto: Monta carpetas como disco en tu PC
- Servidor multimedia: Sirve música/videos desde home server
- Documentación: Hosting de wikis/docs estáticos

## HTTPS con Caddy

### Caddyfile
```
files.tudominio.com {
  reverse_proxy localhost:5000
}
```

### Acceso remoto seguro
Ahora accesible en https://files.tudominio.com con HTTPS automático.

## Gestión y mantenimiento

### Ver logs
```bash
docker logs -f dufs
```

### Reiniciar
```bash
docker restart dufs
```

### Ver espacio usado
```bash
du -sh /mnt/data/
```

### Cambiar permisos sin reiniciar
Edita docker-compose.yml y reinicia:
```bash
docker compose up -d --force-recreate
```

### Backup de archivos
```bash
tar czf backup-$(date +%Y%m%d).tar.gz /mnt/data/
```

### Actualizar a la última versión
```bash
docker pull sigoden/dufs:latest
docker compose up -d
```

## Guía rápida de permisos

### Abreviaciones
- r = Read (lectura)
- w = Write (escritura/upload)
- d = Delete (eliminación)
- rw = Lectura + Escritura
- rwd = Lectura + Escritura + Eliminación
- @/ruta = Aplicado solo a esa ruta

### Ejemplos prácticos
```bash
-a admin:admin@/:rwd
-a viewer:pass@/:r
-a uploads:pass@/incoming:rw
-a guest:pass@/:r
```

## Redes
- 📼 Youtube: [https://www.youtube.com/@genbyte](https://www.youtube.com/@genbyte)
- ⛓ Github: [https://github.com/JLalib](https://github.com/JLalib)
- 💻 Blog: [https://genbyte.blogspot.com/](https://genbyte.blogspot.com/)
- 🐦 X (Twitter): [https://twitter.com/gen_byte](https://twitter.com/gen_byte)