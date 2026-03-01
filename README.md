# Cattleyas-ex-ticas-con-Pollinations
Cattleyas creadas con Pollinations confrontadas con imágenes reales en un presentador de diapositivas
# 🌺 Cattleya Orchid Botanical Carousel

Una galería interactiva y elegante dedicada al género *Cattleya* de orquídeas, implementada como carrusel con miniaturas. Diseñada con un enfoque en la estética botánica clásica y la experiencia de usuario fluida.

![Demo Preview](https://via.placeholder.com/800x400/f7f2ea/7a4870?text=Cattleya+Carousel+Preview)

## ✨ Características Principales

### 🎨 Diseño Botánico Elegante
- **Paleta de colores orgánica**: Tonos de oro (`#b07d35`), musgo (`#4d6645`), orquídea (`#7a4870`) y fondo pergamino (`#f7f2ea`)
- **Tipografía serif clásica**: Fuente *Marcellus* para títulos y *Jost* para contenido
- **Estética vintage botánica**: Inspirada en ilustraciones científicas del siglo XIX [^2^]

### 🖼️ Funcionalidad del Carrusel
- **Transiciones suaves**: Efectos de fade CSS con duración optimizada (0.5s)
- **Navegación intuitiva**: Flechas de navegación con efecto hover y backdrop blur
- **Miniaturas interactivas**: Strip de thumbnails con indicador visual de selección
- **Barra de progreso**: Indicador visual del progreso de navegación

### 🔧 Controles Avanzados
- **Filtro por especies**: Botones de filtrado dinámico para 8 especies de *Cattleya*
- **Switcher de tipo**: Toggle entre "Ilustración Botánica" y "Fotografía"
- **Navegación responsive**: Adaptada para dispositivos móviles (thumb-size ajustable)

## 🛠️ Tecnologías Utilizadas

| Tecnología | Uso |
|------------|-----|
| **HTML5** | Estructura semántica y accesible |
| **CSS3** | Flexbox, CSS Variables, Transiciones, Backdrop-filter |
| **Vanilla JavaScript** | Lógica del carrusel sin dependencias externas |
| **Google Fonts** | Marcellus + Jost para tipografía botánica |

## 🚀 Mejores Prácticas Implementadas

Según las directrices de Google Web.dev y SEO best practices [^6^][^7^]:

- ✅ **Carga estática inicial**: El primer slide se carga directamente en HTML para optimizar LCP
- ✅ **Transformaciones CSS**: Uso de `transform` y `opacity` en lugar de propiedades de layout para evitar CLS
- ✅ **Sin dependencias externas**: Implementación vanilla sin jQuery ni librerías pesadas
- ✅ **Imágenes optimizadas**: Uso de `object-fit: contain` para mantener proporciones
- ✅ **Navegación accesible**: Controles visibles con alto contraste y feedback visual

## 📁 Estructura del Proyecto
