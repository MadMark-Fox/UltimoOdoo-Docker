# 🏢 Odoo + PostgreSQL Stack

Despliegue profesional del ERP **Odoo 18** con base de datos **PostgreSQL 17**, gestionado a través de Docker y optimizado para Portainer.

---

## 📋 Descripción

Este proyecto proporciona una infraestructura robusta y persistente para ejecutar Odoo:

- **Odoo 18.0** — Última versión estable del ERP open-source líder.
- **PostgreSQL 17.0** — Base de datos relacional potente y segura.
- **Persistencia total** — Volúmenes separados para datos y filestore.
- **Configuración incluida** — Archivo `odoo.conf` listo con optimización de rendimiento.
- **Extensible** — Carpeta `addons/` preparada para módulos personalizados.

---

## 🏗️ Arquitectura

```mermaid
graph LR
    subgraph Docker Network
        ODOO[Odoo 18.0] --- DB[(PostgreSQL 17)]
    end

    U[👤 Usuario] -->|":8069 Web"| ODOO
    U -->|":8072 Longpolling"| ODOO

    subgraph Volúmenes
        V1[odoo-web-data] -.-> ODOO
        V2[odoo-db-data] -.-> DB
        A["addons/"] -.-> ODOO
        C["config/odoo.conf"] -.-> ODOO
    end
```

---

## ⚙️ Requisitos previos

- **Docker** y **Docker Compose** instalados
- **2 GB de RAM** mínimo
- Puertos **8069** y **8072** libres

---

## 🚀 Instalación y uso

### 1. Clonar el repositorio
```bash
git clone https://github.com/MadMark-Fox/odoo-docker.git
cd odoo-docker
```

### 2. Configurar variables de entorno
```bash
cp .env.example .env
# Edita .env con tus credenciales
```

### 3. Levantar el stack
```bash
docker compose up -d
```

### 4. Configuración inicial

Accede a **http://localhost:8069** para crear tu primera base de datos:

| Campo | Valor |
|---|---|
| Master Password | `admin` |
| Database Name | `odoo` |
| Email | `admin@example.com` |
| Password | *(la que elijas)* |
| Language | Español |
| Country | España |

---

## 📦 Añadir módulos personalizados

1. Descarga o clona el módulo en la carpeta `addons/`:
   ```bash
   cd addons
   git clone https://github.com/usuario/modulo.git
   ```
2. Reinicia Odoo:
   ```bash
   docker compose restart web
   ```
3. En Odoo, ve a **Ajustes → Activar modo desarrollador**.
4. Ve a **Aplicaciones → Actualizar lista de aplicaciones**.
5. Busca e instala tu módulo.

---

## 💾 Backup y restauración

### Crear backup
```bash
# Backup de la base de datos
docker exec odoo-db pg_dump -U odoo -d odoo > backup_$(date +%Y%m%d).sql

# Backup del filestore
docker cp odoo:/var/lib/odoo/filestore ./filestore_backup
```

### Restaurar backup
```bash
# Restaurar base de datos
cat backup_20260309.sql | docker exec -i odoo-db psql -U odoo -d odoo

# Restaurar filestore
docker cp ./filestore_backup odoo:/var/lib/odoo/filestore
```

---

## 🔧 Comandos útiles

```bash
# Ver logs en tiempo real
docker compose logs -f web

# Reiniciar solo Odoo (sin perder datos)
docker compose restart web

# Acceder a la consola de PostgreSQL
docker exec -it odoo-db psql -U odoo

# Parar todo el stack
docker compose down

# Parar y eliminar TODOS los datos (¡cuidado!)
docker compose down -v
```

---

## 📂 Estructura del proyecto

```
odoo-docker/
├── .env.example          # Variables de entorno (ejemplo)
├── .gitignore
├── docker-compose.yml    # Infraestructura del stack
├── README.md
├── addons/               # Módulos personalizados
│   └── .gitkeep
└── config/
    └── odoo.conf         # Configuración de Odoo
```

---

## 🛠️ Tecnologías utilizadas

![Odoo](https://img.shields.io/badge/-Odoo_18-714B83?style=flat-square&logo=odoo&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL_17-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## 📝 Notas

- **Longpolling** (puerto 8072) es necesario para el chat en vivo y las notificaciones en tiempo real.
- El archivo `config/odoo.conf` incluye optimizaciones de rendimiento (workers, límites de memoria).
- Los logs de Docker están limitados a 10MB × 3 archivos para evitar llenar el disco.
- **Cambiar `admin_passwd`** en `odoo.conf` y las contraseñas del `.env` en producción.

---

## 👤 Autor

**Marcos Bolívar Muñoz** — [@MadMark-Fox](https://github.com/MadMark-Fox)
