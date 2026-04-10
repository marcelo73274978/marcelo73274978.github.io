# 📱 NOVA - Plataforma Digital

Bienvenido a NOVA, una plataforma moderna y profesional para apuestas, juegos y servicios de comercio digital.

## 🎯 Estructura del Proyecto

```
WEB NOVA/
├── index.html                 # Página principal (home)
├── assets/
│   ├── css/
│   │   └── style.css         # Estilos globales (120+ líneas)
│   ├── js/
│   │   └── main.js           # Scripts interactivos
│   └── images/               # Imágenes y recursos
├── pages/                     # Páginas de secciones principales
│   ├── deportes.html         # Apuestas deportivas
│   ├── juegos.html           # Juegos de azar
│   ├── anuncios.html         # Promociones y ofertas
│   ├── comercios.html        # Marketplace y marketing
│   └── otros-servicios.html  # Servicios adicionales
├── components/               # Componentes reutilizables
│   └── (futuro: navbar, footer separados)
└── README.md                 # Este archivo
```

## ✨ Características

### 🎨 Diseño Moderno
- **Efecto Cristal (Glassmorphism)**: Paneles con efecto blur profesional
- **Gradientes Dinámicos**: Colores llamativos y modernos
- **3D Effect**: Animaciones en profundidad
- **Rastreo de Mouse**: Efectos interactivos que siguen el cursor
- **Responsive**: Adaptado para móviles y desktop

### 🚀 Secciones Principales

| Página | Descripción |
|--------|------------|
| **Inicio** | Landing page principal con menú navegable |
| **Deportes** | Apuestas en fútbol, baloncesto, tenis y más |
| **Juegos** | Tragaperras, dados, póker, blackjack, ruleta |
| **Anuncios** | Promociones, bonos y ofertas especiales |
| **Comercios** | Marketplace, publicidad digital, herramientas B2B |
| **Otros Servicios** | Pagos, soporte premium, academia, certificación |

## 🛠️ Cómo Usar

### 1️⃣ Abrir el Proyecto
```bash
# Abre index.html en tu navegador
# O si usas un servidor local:
python -m http.server 8000
# Luego abre: http://localhost:8000
```

### 2️⃣ Modificar Estilos
Edita `assets/css/style.css` para cambiar:
- Colores (variables en `:root`)
- Fuentes y tipografía
- Efectos y animaciones

### 3️⃣ Agregar Interactividad
Edita `assets/js/main.js` para añadir:
- Funciones custom
- Eventos de usuario
- Integraciones API

### 4️⃣ Crear Nuevas Páginas
1. Copia una de las páginas existentes en `pages/`
2. Modifica el contenido
3. Añade un enlace en el menú de `index.html`

## 🎨 Paleta de Colores

```css
--accent: #5e6ad2        /* Indigo principal */
--menu-bg: rgba(8,8,10,0.8)  /* Fondo semitransparente */
--border-highlight: rgba(255,255,255,0.1)  /* Bordes sutiles */
```

### Gradientes Predefinidos
- **Verde-Amarillo-Verde**: `from-emerald-400 via-yellow-300 to-green-500`
- **Indigo-Púrpura**: Para efectos 3D

## 📱 Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **CSS3**: Diseños avanzados (Grid, Flexbox, 3D)
- **JavaScript ES6+**: Interactividad sin dependencias
- **Tailwind CSS**: Framework de utilidades
- **Google Fonts**: Inter, JetBrains Mono

## 🔧 Personalización

### Cambiar Logo/Título
En `index.html` línea 19:
```html
<title>NOVA - Gana hasta 200%</title>
```

### Cambiar Imagen de Fondo
En `assets/css/style.css` línea 9:
```css
background: url('tu-imagen-aqui.jpg');
```

### Añadir Nuevas Categorías
1. Crea `pages/nueva-seccion.html`
2. Copia el template de cualquier página existente
3. Personaliza contenido
4. Añade en el menú de `index.html`

## 📊 Estadísticas

- **Total de Páginas**: 6 (inicio + 5 secciones)
- **Líneas de CSS**: 120+
- **Líneas de JS**: 60+
- **Efectos Especiales**: 6+
- **Colores Base**: 3+

## 🔐 Seguridad

> ⚠️ **Nota Importante**: Este es un template front-end. Para producción necesitarás:
> - Backend seguro para transacciones
> - Encriptación de datos
> - Validación de seguridad
> - Cumplimiento normativo (si es requerido)

## 📞 Soporte

Para agregar funcionalidades:
1. Consulta `assets/js/main.js` para funciones disponibles
2. Usa las clases CSS predefinidas en `assets/css/style.css`
3. Sigue el patrón de las páginas existentes

## 📄 Licencia

Proyecto creado para NOVA. Todos los derechos reservados.

---

**¡Hecho con ❤️ para una experiencia digital premium!**
# NOVA_WEB
