# 🐾 Fundación Patitas Felices - Sitio Web

Sitio web responsivo de la **Fundación Patitas Felices**, una organización dedicada al rescate, cuidado y adopción de mascotas. El proyecto está construido con **HTML5 y CSS puro**, sin dependencias de JavaScript.

---
## ✨ Características

### 🎠 Carrusel Automático
- Carrusel CSS-only con rotación automática cada 3 segundos
- 3 imágenes que alternan con transiciones suave (fade)
- **Pausa al pasar el mouse** (pause-on-hover)
- Ciclo completo de 9 segundos con animación keyframes

### 📱 Diseño Responsive
- Optimizado para **dispositivos móviles, tablets y escritorio**
- Puntos de quiebre en: 600px, 900px, 1200px
- Utiliza `clamp()` para dimensionamiento fluido
- Sidebars adaptativos que se ajustan según el tamaño de pantalla

### 🏠 Múltiples Páginas
- **index.html**: Página principal con carrusel, testimonios y llamadas a acción
- **adopcion.html**: Catálogo de 8 mascotas disponibles para adopción
- **contacto.html**: Formulario de contacto e información de atención

### 🐶 Catálogo de Adopción
- 8 mascotas disponibles con fichas completas:
  - Bombay, Coker, Frances, Maine Coon
  - Persa, Yorkshire, Rex, Siamés
- Cada ficha incluye: foto, nombre, edad, sexo, estado, descripción


**Nota importante:** El proyecto es **100% CSS puro**, sin dependencias JavaScript.

---

## 📁 Estructura del Proyecto

```
proyecto CSS y HTML/
├── index.html              # Página principal
├── adopcion.html           # Catálogo de adopción
├── contacto.html           # Página de contacto
├── estilo.css              # Hoja de estilos completa
├── README.md               # Este archivo
└── imagenes/               # Carpeta de imágenes
    ├── perro-rescatado.jpg          # Carrusel
    ├── cuidados.jpg                 # Carrusel
    ├── Yorkshire-Terrier-perro.webp # Carrusel
    ├── bombay.jpg                   # Adopción
    ├── coker.jpg                    # Adopción
    ├── frances.jpg                  # Adopción
    ├── maine coon.jpg               # Adopción
    ├── persa.jpg                    # Adopción
    ├── R.jpg                        # Adopción
    └── siames.webp                  # Adopción
```

---

## 📄 Descripción de Archivos

### **index.html** (~120 líneas)
Página de inicio del sitio con:
- **Banner heroico** (80vh) con gradiente y branding
- **Carrusel CSS** con 3 imágenes que rotan cada 3 segundos
- **Sección "Sobre Nosotros"** con descripción de la fundación
- **4 Tarjetas destacadas:**
  - Adopta → enlace a `adopcion.html`
  - Donaciones
  - Voluntariado
  - Contacto → enlace a `contacto.html`
- **Sección de testimonios** (3 testimonios de adoptantes)
- **Formulario de contacto** rápido
- **Sidebar "Nuestra Misión"** (derecha, fijo)
- **Sidebar "Nuestra Visión"** (izquierda, fijo)
- **Footer** con información legal

### **adopcion.html** (~122 líneas)
Catálogo de mascotas disponibles:
- **Header navegable** con enlace a inicio
- **Grid responsivo** de 8 fichas de adopción
- Cada ficha incluye:
  - Imagen de la mascota
  - Nombre
  - Datos (edad, sexo, estado)
  - Descripción corta
  - Botón "Quiero adoptar" → `contacto.html`
- **Mascotas disponibles:**
  1. Bombay (gato negro)
  2. Coker (perro marrón)
  3. Frances (bulldog francés)
  4. Maine Coon (gato grande)
  5. Persa (gato persa)
  6. Yorkshire (perro pequeño)
  7. Rex (mascota especial)
  8. Siamés (gato siamés)

### **contacto.html** (~120 líneas)
Página de contacto e información:
- **Header navegable** consistente
- **Grid de contacto** (3 columnas en escritorio, responsive en móvil):
  - Sección "Datos" con email, teléfono y dirección
  - Sección "Horario de Atención"
  - Formulario de contacto
- **Información de ubicación:**
  - Email: `info@FPfelices.com.co`
  - Teléfono: `+57 302 5751 035`
  - Dirección: Km 4 Anillo Vial Río Frío, Floridablanca, Colombia
- **Horario de atención:**
  - Lunes-Viernes: 7:00 AM - 4:00 PM
  - Sábados: 10:00 AM - 2:00 PM
  - Domingos: Cerrado

### **estilo.css** (~512 líneas)
Hoja de estilos completa que incluye:

#### Carrusel CSS-only (líneas ~95-138)
```css
.slide { animation: fade 9s infinite; }
.slides .slide:nth-child(1) { animation-delay: 0s; }
.slides .slide:nth-child(2) { animation-delay: -3s; }
.slides .slide:nth-child(3) { animation-delay: -6s; }

@keyframes fade {
  0% { opacity: 1; }
  30% { opacity: 1; }
  33.333% { opacity: 0; }
  100% { opacity: 0; }
}

.carousel:hover .slide { animation-play-state: paused; }
```

#### Sidebars Responsivos (líneas ~420-520)
- `.vision`: Sidebar izquierdo (300px, gradiente morado)
- `.mision`: Sidebar derecho (300px, gradiente naranja)
- Reducen a 250px en tablets (900px)
- Se convierten a relative en móvil (600px)

#### Layouts
- **CSS Grid** para galería y catálogo (auto-fit, minmax 260px)
- **Flexbox** para centrado y alineación
- **object-fit: contain** en carrusel (sin cropping)
- **object-fit: cover** en galería/catálogo (fit-and-crop)

#### Márgenes del Body
```css
body {
  margin-left: 300px;  /* Espacio para sidebar visión */
  margin-right: 300px; /* Espacio para sidebar misión */
}
```

**Técnicas responsivas:**
- `clamp(min, pref, max)` para tamaños fluidos
- `width: 100%; max-width: X` para contenedores
- `grid: auto-fit; minmax(260px, 1fr)` para galería fluida
- Media queries anidadas para especificidad

### Imágenes
- **Carrusel:** `object-fit: contain` → muestra imagen completa (puede tener letterbox)
- **Galería/Catálogo:** `object-fit: cover` → llena el espacio (puede recortar)
- **Lazy loading:** Todas usan `loading="lazy"` para mejor performance
- **Formatos:** JPG para fotos, WEBP para optimización

---

## 🚀 Instalación y Uso

### Requisitos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- No requiere instalación de dependencias

### Pasos para usar

1. **Descargar/clonar el proyecto:**
   ```bash
   git clone <repositorio>
   cd "proyecto CSS y HTML"
   ```

2. **Abrir en navegador:**
   - Opción A: Doble-click en `index.html`
   - Opción B: Click derecho → "Abrir con" → navegador
   - Opción C: Servir con live server (recomendado)

3. **Navegar por el sitio:**
   - **Inicio:** Carrusel automático, testimonios, acciones
   - **Adoptar:** Catálogo de 8 mascotas
   - **Contacto:** Formulario e información


## 📝 Notas Técnicas

### CSS Puro - Sin JavaScript
- ✅ Carrusel funcional con CSS keyframes
- ✅ Pause-on-hover con `:hover`
- ✅ Responsive design sin scripts
- ✅ Animaciones suaves y eficientes

**Autor:** Equipo de Desarrollo: LEONARDO JOSUE VANEGAS CELIS - Fundación Patitas Felices