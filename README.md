# 🐾 VitalPet — Sitio Web Veterinario en Odoo 18

> Módulo personalizado de sitio web para la clínica veterinaria **VitalPet**, ubicada en **Ambato, Ecuador**.  
> Desarrollado sobre **Odoo 18** con Docker, usando **QWeb**, **Bootstrap 5** y CSS/JS propios.

---

## 📋 Tabla de Contenidos

- [Descripción General](#descripción-general)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Páginas del Sitio](#páginas-del-sitio)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Paleta de Colores](#paleta-de-colores)
- [Requisitos Previos](#requisitos-previos)
- [Instalación y Arranque](#instalación-y-arranque)
- [Activar el Módulo en Odoo](#activar-el-módulo-en-odoo)
- [Comandos Útiles](#comandos-útiles)
- [Estructura de Archivos](#estructura-de-archivos)
- [Personalización](#personalización)

---

## 📖 Descripción General

**VitalPet** es un módulo de sitio web completamente personalizado para Odoo 18. No utiliza el constructor de páginas nativo de Odoo — todas las páginas están desarrolladas a medida con templates QWeb, CSS propio y JavaScript vanilla, logrando un diseño moderno, responsivo y de alto rendimiento.

### Características principales

- ✅ Diseño 100% responsivo (mobile-first)
- ✅ Animaciones suaves con IntersectionObserver (sin dependencias externas)
- ✅ Navbar sticky con estado activo detectado server-side (QWeb)
- ✅ Paleta de colores coherente basada en variables CSS
- ✅ Fotos reales desde Unsplash con fallback a iniciales si no cargan
- ✅ Formulario de contacto integrado
- ✅ Sección de planes/precios
- ✅ Footer y navbar como snippets reutilizables
- ✅ Sitemap habilitado para SEO

---

## 🗂 Estructura del Proyecto

```
expo odoo/
├── docker-compose.yml          # Configuración de Docker (Odoo 18 + PostgreSQL 15)
├── README.md                   # Este archivo
└── addons/
    └── veterinaria_web/        # Módulo principal
        ├── __manifest__.py     # Metadatos del módulo (nombre, versión, assets)
        ├── __init__.py
        ├── controllers/
        │   └── main.py         # Rutas HTTP y datos de cada página
        ├── models/
        │   └── models.py
        ├── static/
        │   └── src/
        │       ├── css/
        │       │   ├── variables.css   # Variables globales (colores, fuentes, sombras)
        │       │   ├── layout.css      # Navbar, footer, botones, sección base
        │       │   ├── inicio.css      # Estilos de la landing page
        │       │   ├── servicios.css   # Estilos de servicios y planes
        │       │   ├── nosotros.css    # Estilos de la página Nosotros
        │       │   ├── contacto.css    # Estilos del formulario de contacto
        │       │   └── animations.css  # Keyframes y clases de animación
        │       └── js/
        │           └── main.js         # Animaciones, navbar móvil, contador stats
        └── views/
            ├── assets.xml              # Registro de assets CSS/JS
            ├── layout.xml              # Layout base del sitio
            ├── templates.xml
            ├── views.xml
            ├── snippets/
            │   ├── navbar.xml          # Barra de navegación reutilizable
            │   └── footer.xml          # Pie de página reutilizable
            └── pages/
                ├── inicio.xml          # Página de inicio (landing)
                ├── servicios.xml       # Catálogo de servicios y planes
                ├── nosotros.xml        # Historia, valores y equipo
                └── contacto.xml        # Formulario y mapa de contacto
```

---

## 📄 Páginas del Sitio

### 🏠 Inicio — `/`
La landing page principal con:
- **Hero section** con gradiente oscuro, partículas decorativas y cards flotantes animadas mostrando estadísticas clave
- **Servicios destacados** — grid de 4 servicios con íconos y descripción
- **Sección de estadísticas** — +5.000 mascotas, 10+ años, 12 especialistas, 4.9★
- **App Móvil** — sección promocional con mockup de teléfono animado
- **Testimonios** — 3 tarjetas de clientes reales con avatares de colores
- **CTA final** — llamada a la acción con gradiente teal→púrpura

### 🩺 Servicios — `/servicios`
- **Grid de 8 servicios** renderizados dinámicamente desde el controlador Python:
  - Consulta General, Vacunación, Cirugía, Laboratorio Clínico
  - Farmacia Veterinaria, App Móvil, Agenda de Citas, Historial Clínico
- **Planes de membresía** — 3 planes con lista de beneficios:
  - 🔹 **Plan Básico** — $29/mes: 1 consulta, historial digital, vacunas, app móvil
  - ⭐ **Plan Pro** — $59/mes: consultas ilimitadas, vacunación incluida, 20% dto. laboratorio
  - 💎 **Plan Premium** — $99/mes: cobertura total, laboratorio y cirugías incluidas
- El **Plan Pro** tiene diseño destacado con fondo en gradiente

### 👥 Nosotros — `/nosotros`
- **Historia** — grid de 3 fotos Unsplash (1 grande + 2 pequeñas con pills de stats)
- **Valores** — 4 tarjetas (Amor y Empatía, Excelencia Técnica, Transparencia, Responsabilidad)
- **Equipo** — 4 doctores con foto, nombre, cargo y descripción. Fallback a iniciales si la foto no carga
- **Certificaciones** — AVMA, WSAVA, ISO 9001, Top Vet 2024, Bienestar Animal

### 📞 Contacto — `/contacto`
- **4 tarjetas de información**:
  - 📍 Dirección: Av. Cevallos 12-34 y Mera, Ambato, Ecuador
  - 📞 Teléfono: +593 99 123 4567 (WhatsApp)
  - ✉️ Email: info@vitalpet.com
  - 🕐 Horarios: Lunes–Viernes 8h–19h, Sábado 8h–16h
- **Formulario de contacto** con campos: Nombre, Email, Teléfono, Tipo de mascota, Mensaje
- **Mapa embebido** de Google Maps apuntando a Ambato, Ecuador
- **Tabla de horarios** de atención detallada

### 🧩 Snippets reutilizables
- **Navbar** (`navbar.xml`): Logo VitalPet, links de navegación (Inicio, Servicios, Nosotros, Contacto), botón CTA "Agendar Cita". El link activo se detecta server-side con `request.httprequest.path` en QWeb
- **Footer** (`footer.xml`): Logo, descripción, links rápidos, información de contacto (Ambato), redes sociales, copyright

---

## 🛠 Tecnologías Utilizadas

| Tecnología | Uso |
|---|---|
| **Odoo 18** | Framework base, ORM, routing HTTP, templates QWeb |
| **PostgreSQL 15** | Base de datos |
| **Docker + Docker Compose** | Contenedores para desarrollo |
| **QWeb** | Motor de templates del frontend |
| **Bootstrap 5** | Grid y utilidades (incluido por Odoo) |
| **Font Awesome 4** | Iconografía (incluido por Odoo website) |
| **CSS Variables** | Sistema de diseño con tokens de color y espaciado |
| **JavaScript Vanilla** | Animaciones, navbar móvil, contadores |
| **IntersectionObserver API** | Animaciones al hacer scroll sin librerías externas |
| **Unsplash** | Fotografías de alta calidad (libre de derechos) |

---

## 🎨 Paleta de Colores

| Variable CSS | Valor | Uso |
|---|---|---|
| `--vp-primary` | `#40C2D6` | Teal — color principal, botones, links activos |
| `--vp-primary-dark` | `#2BA8BC` | Hover de botones primarios |
| `--vp-primary-light` | `#6DD4E3` | Badges del hero |
| `--vp-secondary` | `#9B7EBD` | Púrpura — color secundario, gradientes |
| `--vp-secondary-dark` | `#7C5FA0` | Hover secundario |
| `--vp-accent` | `#F4A4C3` | Rosa — acento, tercer elemento |
| `--vp-dark` | `#1A2B3C` | Fondo navbar, footer, textos principales |
| `--vp-bg-light` | `#EDF7FA` | Fondo de secciones alternas |
| `--vp-white` | `#F7FCFD` | Fondo general (blanco suavizado) |
| `--vp-gradient` | `#40C2D6 → #9B7EBD` | Gradiente principal teal→púrpura |

---

## ✅ Requisitos Previos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado y corriendo
- Puerto **8070** libre en tu máquina
- 4 GB de RAM disponibles recomendados (Odoo es pesado)

---

## 🚀 Instalación y Arranque

### 1. Clonar o descargar el proyecto

```bash
git clone <url-del-repositorio> "expo odoo"
cd "expo odoo"
```

O simplemente descomprime el ZIP en una carpeta llamada `expo odoo`.

### 2. Levantar los contenedores

```bash
docker compose up -d
```

Esto levanta dos contenedores:
- `vitalpet-db` — PostgreSQL 15 en el puerto 5432
- `vitalpet-odoo` — Odoo 18 accesible en el puerto **8070**

> ⏳ La primera vez tarda 1-2 minutos mientras Odoo inicializa internamente.

### 3. Abrir el navegador

```
http://localhost:8070
```

---

## 🔧 Activar el Módulo en Odoo

### Primera vez — Crear base de datos e instalar

1. Abre `http://localhost:8070` en el navegador
2. Crea una base de datos:

   | Campo | Valor sugerido |
   |---|---|
   | Master Password | `admin` |
   | Database Name | `vitalpet` |
   | Email | `admin@vitalpet.com` |
   | Password | `admin` |
   | Language | Español (Ecuador) |
   | Demo data | ❌ Desmarcar |

3. Haz clic en **Create Database** y espera que cargue
4. Ve a **Configuración → Activar modo desarrollador** (al final de la página)
5. Ve a **Aplicaciones** en el menú superior
6. Busca `VitalPet` y haz clic en **Instalar**
7. Abre `http://localhost:8070/` para ver el sitio web completo ✅

---

### Recargar el módulo después de hacer cambios

Cada vez que modifiques archivos **XML o Python**, ejecuta este comando:

```bash
docker exec vitalpet-odoo odoo -d vitalpet -u veterinaria_web --stop-after-init --db_host=db --db_port=5432 --db_user=odoo --db_password=odoo && docker restart vitalpet-odoo
```

> Reemplaza `vitalpet` por el nombre de tu base de datos si usaste otro.

> ⚠️ Para cambios en **CSS o JS** no es necesario recargar el módulo — solo haz **Ctrl + Shift + R** en el navegador para limpiar la caché.

---

## 💻 Comandos Útiles

```bash
# Levantar contenedores en segundo plano
docker compose up -d

# Ver logs en tiempo real
docker compose logs -f odoo

# Ver solo los últimos 50 mensajes de log
docker compose logs --tail=50 odoo

# Detener los contenedores (sin borrar datos)
docker compose down

# Detener y borrar volúmenes ⚠️ (borra la base de datos)
docker compose down -v

# Reiniciar solo Odoo sin reconstruir
docker restart vitalpet-odoo

# Acceder a la terminal del contenedor de Odoo
docker exec -it vitalpet-odoo bash

# Acceder a la base de datos PostgreSQL
docker exec -it vitalpet-db psql -U odoo -d vitalpet

# Ver el estado de los contenedores
docker ps
```

---

## 📁 Detalle de Archivos Clave

### `controllers/main.py`
Controlador Python con las 4 rutas del sitio:

| Ruta | Método | Datos enviados al template |
|---|---|---|
| `/` | `pagina_inicio` | `titulo_pagina` |
| `/servicios` | `pagina_servicios` | `titulo_pagina`, lista `servicios[]` |
| `/nosotros` | `pagina_nosotros` | `titulo_pagina`, lista `equipo[]` |
| `/contacto` | `pagina_contacto` | `titulo_pagina` |

Los datos de servicios y equipo se definen como listas de diccionarios Python directamente en el controlador, sin necesidad de modelos de base de datos.

### `static/src/css/variables.css`
Define todos los tokens de diseño del sistema:
- Colores principales, secundarios y neutros
- Tipografía: `Inter` (texto) y `Poppins` (títulos)
- Radios de borde, sombras y transiciones CSS
- Gradientes reutilizables

### `static/src/js/main.js`
Tres funciones principales registradas como módulo Odoo (`@odoo-module`):
- **`initAnimations()`** — activa fade/scale al hacer scroll via `IntersectionObserver`
- **`initMobileNav()`** — toggle del menú hamburguesa en móvil con animación CSS
- **`initActiveNavLink()`** — respaldo cliente para marcar el link activo del navbar

---

## ✏️ Personalización

### Cambiar los datos del equipo
Edita el array `equipo` en `controllers/main.py`:
```python
{
    'nombre': 'Dr. Nombre Apellido',
    'cargo': 'Especialidad',
    'descripcion': 'Descripción breve del profesional.',
    'iniciales': 'NA',           # Se muestran si la foto no carga
    'color': '#40C2D6',          # Color del fondo de las iniciales
    'foto': 'https://url-foto.jpg',
},
```

### Cambiar los servicios
Edita el array `servicios` en `controllers/main.py`. Los íconos deben ser de [Font Awesome 4](https://fontawesome.com/v4/icons/) con prefijo `fa-`:
```python
{
    'icono': 'fa-heartbeat',
    'titulo': 'Nombre del Servicio',
    'descripcion': 'Descripción corta.',
    'color': '#40C2D6',
},
```

### Cambiar colores del sitio
Edita `static/src/css/variables.css` — todos los colores del sitio se actualizarán al instante.

### Cambiar dirección o datos de contacto
- `views/pages/contacto.xml` — tarjetas de información y enlace a Google Maps
- `views/snippets/footer.xml` — dirección en el pie de página

### Cambiar precios de los planes
Edita directamente los valores en `views/pages/servicios.xml` dentro de los elementos `.vp-plan-price`.

---

## 👨‍💻 Desarrollado por

**VitalPet Dev Team**  
Clínica Veterinaria VitalPet — Ambato, Ecuador  
Versión del módulo: `18.0.1.0.0`  
Odoo: 18.0 | PostgreSQL: 15 | Licencia: LGPL-3

