# ☕ Café Tentación Sorata - Sitio Web PWA

¡Bienvenido al sitio web oficial de **Café Tentación Sorata**! Este es un sitio web moderno, responsivo y progresivo (PWA) diseñado para ofrecer la mejor experiencia a nuestros clientes.

## 🌟 Características Principales

### ✨ Diseño Espectacular
- **Diseño Moderno**: Interfaz atractiva con colores cálidos inspirados en el café
- **Animaciones Suaves**: Transiciones elegantes y efectos visuales atractivos
- **Tipografía Premium**: Fuentes Google Fonts (Playfair Display & Poppins)
- **Iconos Emoji**: Visuales atractivos sin necesidad de librerías externas

### 📱 100% Responsivo
- **Mobile First**: Optimizado para dispositivos móviles
- **Adaptable**: Se ve perfecto en celulares, tablets y computadoras
- **Menú Hamburguesa**: Navegación móvil intuitiva
- **Breakpoints**: Múltiples puntos de quiebre para todos los tamaños de pantalla

### 🚀 Progressive Web App (PWA)
- **Instalable**: Puedes instalarlo como aplicación en tu celular o PC
- **Offline**: Funciona sin conexión a internet
- **Rápido**: Carga instantánea gracias al Service Worker
- **Actualizable**: Se actualiza automáticamente cuando hay cambios

### 🔗 Páginas Incluidas
1. **Inicio** - Página principal con presentación del café
2. **Menú** - Catálogo completo de bebidas y postres
3. **Nosotros** - Historia, valores y equipo
4. **Galería** - Fotos con lightbox y filtros
5. **Contacto** - Formulario, información y ubicación

## 📁 Estructura del Proyecto

```
cafe-tentacion-sorata/
├── index.html              # Página principal
├── manifest.json           # Configuración PWA
├── sw.js                   # Service Worker
├── css/
│   └── styles.css          # Estilos principales
├── js/
│   └── app.js              # JavaScript principal
├── pages/
│   ├── menu.html           # Página del menú
│   ├── nosotros.html       # Página sobre nosotros
│   ├── galeria.html        # Galería de fotos
│   └── contacto.html       # Página de contacto
└── images/
    └── logo.svg            # Logo del café
```

## 🛠️ Instalación y Uso

### Opción 1: Abrir Directamente
1. Navega a la carpeta `cafe-tentacion-sorata`
2. Abre `index.html` en tu navegador favorito

### Opción 2: Servidor Local (Recomendado para PWA)
```bash
# Con Python 3
python3 -m http.server 8000

# Con Node.js (npx)
npx serve .

# Con PHP
php -S localhost:8000
```

Luego abre `http://localhost:8000` en tu navegador.

### Opción 3: Despliegue en Producción
Puedes subir este sitio a:
- **GitHub Pages**
- **Netlify**
- **Vercel**
- **Apache/Nginx**

## 📲 Cómo Instalar la PWA

### En Android (Chrome)
1. Abre el sitio en Chrome
2. Toca el menú (tres puntos)
3. Selecciona "Instalar aplicación" o "Agregar a pantalla principal"

### En iOS (Safari)
1. Abre el sitio en Safari
2. Toca el botón Compartir
3. Selecciona "Agregar a inicio"

### En PC (Chrome/Edge)
1. Abre el sitio
2. Busca el ícono de instalación en la barra de direcciones
3. Haz clic en "Instalar"

## 🎨 Personalización

### Cambiar Colores
Edita las variables CSS en `css/styles.css`:
```css
:root {
    --color-primary: #6F4E37;    /* Color principal */
    --color-secondary: #8B6F47;  /* Color secundario */
    --color-accent: #D4A574;     /* Color de acento */
}
```

### Modificar el Menú
Edita `pages/menu.html` para cambiar precios y productos.

### Actualizar Información
- **Contacto**: `pages/contacto.html`
- **Nosotros**: `pages/nosotros.html`
- **Horarios**: Todos los archivos HTML (footer)

## 🌐 Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Estilos modernos con Grid y Flexbox
- **JavaScript ES6+** - Funcionalidades interactivas
- **Service Workers** - Funcionalidad offline
- **Web App Manifest** - Instalabilidad PWA
- **Google Fonts** - Tipografías premium

## 📞 Contacto

Para soporte o preguntas sobre este sitio web:
- Email: info@cafetentacion.com
- Teléfono: +591 777 12345
- Ubicación: Plaza Principal de Sorata, La Paz - Bolivia

## 📄 Licencia

Este proyecto es propiedad de Café Tentación Sorata. Todos los derechos reservados © 2024.

---

**¡Disfruta de la experiencia Café Tentación!** ☕🏔️
