# Guía Completa: Desplegar API con Docker + Nginx

Esta guía te ayudará a crear un Dockerfile, configurar Docker Compose, gestionar volúmenes y redes, y conectar tu API con Nginx.

---

## 📋 Prerrequisitos

```bash
# Verificar que Docker está instalado
docker --version

# Verificar Docker Compose
docker-compose --version

# Si no están instalados:
sudo apt update
sudo apt install docker.io docker-compose -y
```

---

## 🌐 Paso 1: Verificar/Crear la Red Docker

```bash
# Verificar si la red existe
docker network ls | grep udi_encb_network

# Si NO existe, crearla
docker network create udi_encb_network

# Ver detalles de la red
docker network inspect udi_encb_network

# Ver qué contenedores están conectados
docker network inspect udi_encb_network | grep "Name"
```

**Salida esperada:**
```
NETWORK ID     NAME                DRIVER    SCOPE
abc123def456   udi_encb_network    bridge    local
```

---

## 📦 Paso 2: Crear Dockerfile para tu API

Crea la estructura de directorios:

```bash
mkdir -p ~/docker/apis
cd ~/docker/apis
```

### Para API en Node.js

Crea un archivo `Dockerfile` en la raíz de la API. Este ejemplo es de una aplicación de Node.js.

```dockerfile
# Imagen base
FROM node:18-alpine

# Directorio de trabajo
WORKDIR /app

# Copiar package.json y package-lock.json
COPY package*.json ./

# Instalar dependencias
RUN npm ci

# Copiar código fuente
COPY . .

# Exponer puerto (interno del contenedor)
EXPOSE 3000

# Variables de entorno por defecto
ENV PORT=3000

# Usuario no-root para seguridad
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
USER nodejs


# Comando de inicio
CMD ["node", "server.js"]
```


---

## 🐳 Paso 3: Crear Docker Compose

Crea un archivo `docker-compose.yml` en la raíz del proyecto junto al Dockerfile. Es necesario agregar la API a la network `udi_encb_network` para que se pueda tener acceso a la BD. Además, si la API genera logs o almacena información de algún tipo, es necesario tener uno o varios volúmenes configurados para que los datos persistan. Además, es necesario exponer el puerto de la aplicación hacia un puerto de la máquina.

```yaml
version: '3.8'

services:
  # API de Usuarios (Node.js)
  api_usuarios:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: api_usuarios
    restart: unless-stopped
    networks:
      - udi_encb_network
    ports:
      - "3001:3000"  # host:container
    environment:
      NODE_ENV: production
      PORT: 3000
      DB_HOST: postgres_udi  # Nombre del servicio
      DB_PORT: 5432
      DB_NAME: udi_encb_db
      DB_USER: udi_admin
      DB_PASSWORD: ${DB_PASSWORD:-changeme123}
    volumes:
      - api_usuarios_logs:/app/logs
    
networks:
  udi_encb_network:
    external: true  # Usa la red existente

```

---

## 🔧 Paso 5: Construir y Levantar los Contenedores

```bash
# Para construir y ejecutar el contenedor.
sudo docker compose up -d --build

# Comprobar la creación del contenedor.
sudo docker ps
```

**Salida esperada:**
```
NAME              IMAGE                    STATUS              PORTS
api_usuarios      docker_api_usuarios      Up 10 seconds       0.0.0.0:3001->3000/tcp
ds
```
---

## 🌐 Paso 6: Configurar Nginx
En este ejemplo se usará el mismo proyecto de Node.js. Pero los nombres y rutas se tienen que adaptar al proyecto en cuestión.

Edita `/etc/nginx/sites-available/udi_encb`

Primero se tiene que agregar un upstream correspondiente al servidor de la API
```nginx
upstream mi_api {
    server localhost:5001;
    # Se pueden agregar más de un proceso para el mismo servicio
}
```

Luego se tiene que agregar la regla para recibir las peticiones HTTP. Cada dirección de una API debe comenzar con `/api/{nombre_unico}` y debe colocarse antes de `location / {...`. Hay que revisar los headers y otras configuraciones dependiendo de la API a implementar.

```nginx
location /api/productos {
        proxy_pass http://api_productos;
        proxy_http_version 1.1;
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
```

**NOTA:** La posición de los distintos `location`'s dentro del archivo es importante, ya que Nginx compara las rutas de acceso dentro del archivo de arriba hacia abajo. La ruta `/` siempre debe ir al final, ya que es la que pertenece a la página web. 

Ejemplo completo de configuración de Nginx.

```nginx
# Upstreams (backends)
upstream api_usuarios {
    server localhost:3001;
    # Para múltiples instancias (load balancing):
    # server localhost:3002;
    # server localhost:3003;
}

upstream api_productos {
    server localhost:8001;
}

server {
    listen 80;
    server_name tudominio.com www.tudominio.com;

    # Logs
    access_log /var/log/nginx/udi_encb_access.log;
    error_log /var/log/nginx/udi_encb_error.log;

    # Seguridad
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Tamaño máximo de uploads
    client_max_body_size 10M;

    # ==========================================
    # APIs
    # ==========================================
    
    # API Usuarios
    location /api/usuarios {
        proxy_pass http://api_usuarios;
        proxy_http_version 1.1;
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        
        # CORS (si es necesario)
        add_header Access-Control-Allow-Origin * always;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Content-Type, Authorization" always;
        
        # Manejar OPTIONS preflight
        if ($request_method = 'OPTIONS') {
            return 204;
        }
    }

    # API Productos
    location /api/productos {
        proxy_pass http://api_productos;
        proxy_http_version 1.1;
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

  

    # ==========================================
    # Frontend (React)
    # ==========================================
    
    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # Assets estáticos con caché
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf)$ {
        root /var/www/html;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

### Activar y verificar configuración de Nginx

```bash
# Verificar sintaxis
sudo nginx -t

# Si la configuración es nueva, activarla, si ya existe no es necesario volver a crearla
sudo ln -s /etc/nginx/sites-available/udi_encb /etc/nginx/sites-enabled/

# Recargar Nginx
sudo nginx -s reload

```

---



---

## 📊 Comandos Útiles de Docker

### Gestión de contenedores

```bash
# Ver contenedores corriendo
docker-compose ps
docker ps

# Ver todos los contenedores (incluidos detenidos)
docker ps -a

# Detener servicios
docker-compose stop

# Detener un servicio específico
docker-compose stop api_usuarios

# Iniciar servicios
docker-compose start

# Reiniciar servicios
docker-compose restart

# Detener y eliminar contenedores
docker-compose down

# Detener, eliminar contenedores y volúmenes
docker-compose down -v
```

### Logs y debugging

```bash
# Ver logs
docker-compose logs

# Logs de un servicio específico
docker-compose logs api_usuarios

# Últimas 100 líneas
docker-compose logs --tail=100 api_usuarios

# Logs en tiempo real
docker-compose logs -f

# Entrar a un contenedor
docker exec -it api_usuarios sh
docker exec -it postgres_udi psql -U udi_admin -d udi_encb_db

# Ver procesos dentro del contenedor
docker top api_usuarios

# Ver uso de recursos
docker stats

# Inspeccionar contenedor
docker inspect api_usuarios
```

### Gestión de imágenes

```bash
# Listar imágenes
docker images

# Eliminar imagen
docker rmi nombre_imagen

# Eliminar imágenes sin usar
docker image prune

# Reconstruir imagen
docker-compose build api_usuarios

# Reconstruir sin caché
docker-compose build --no-cache api_usuarios

# Pull imagen actualizada
docker-compose pull
```

### Gestión de volúmenes

```bash
# Listar volúmenes
docker volume ls

# Inspeccionar volumen
docker volume inspect docker_postgres_data

# Hacer backup de volumen
docker run --rm -v docker_postgres_data:/data -v $(pwd):/backup \
  alpine tar czf /backup/postgres_backup_$(date +%Y%m%d).tar.gz /data

# Restaurar volumen desde backup
docker run --rm -v docker_postgres_data:/data -v $(pwd):/backup \
  alpine tar xzf /backup/postgres_backup_20250101.tar.gz -C /

# Eliminar volúmenes sin usar
docker volume prune
```

**¡Listo! Tu API está desplegada con Docker y conectada a Nginx.**