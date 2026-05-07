# 🎉 CumplePili - Búsqueda del Tesoro Interactiva

> Un juego interactivo y personalizado para celebrar cumpleaños especiales con desafíos, misterios y recompensas sorprendentes 💖

## 🎮 ¿Qué es CumplePili?

CumplePili es una **aventura interactiva de cumpleaños** diseñada para sorprender y entretener. El jugador debe resolver desafíos en 4 niveles diferentes para desbloquear la sorpresa final: **¡Un premio mayor!** 🏆

## ✨ Características

- 🎯 **4 Niveles de Desafíos**: Cada nivel presenta una prueba diferente
- 🎁 **Recompensas en Cada Nivel**: Sorpresas y regalos a lo largo del camino
- 🏆 **Premio Final**: Una gift card con valor especial (completamente personalizable)
- 💌 **Mensajes Personalizados**: Todo diseñado especialmente para la persona
- 📱 **Diseño Responsivo**: Se adapta perfectamente a cualquier dispositivo
- 🎨 **Interfaz Visual Atractiva**: Gradientes modernos, animaciones suaves y emojis
- 🔔 **Alertas Interactivas**: Usa SweetAlert2 para experiencia mejorada

## 🗂️ Estructura del Proyecto

```
CumplePili/
├── index.html          # Página de inicio - introducción a la aventura
├── nivel1.html         # Primer desafío (código oculto)
├── nivel2.html         # Segundo desafío
├── nivel3.html         # Tercer desafío
├── nivel4.html         # Cuarto desafío y premio final (Gift Card)
├── style.css           # Estilos globales compartidos
└── README.md          # Este archivo
```

## 📋 Niveles

### 🏠 Inicio - `index.html`
Bienvenida a la aventura. Explica el concepto de la búsqueda del tesoro con 4 niveles y recompensas.

### 🔐 Nivel 1 - Código Oculto
Desafío: Ingresar un código de 4 números encontrado en la casa.
- Validación de entrada numérica
- Mensajes de error y éxito

### 🎯 Nivel 2 - Segundo Desafío
Desafío personalizado (configurable).

### 🏅 Nivel 3 - Tercer Desafío
Desafío personalizado (configurable).

### 🎁 Nivel 4 - Premio Mayor
El punto culminante: Una **Gift Card de $100.000** con funcionalidades de:
- Copiar código de la tarjeta
- Compartir en redes sociales
- Animaciones y efectos visuales

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Estilos modernos con gradientes y animaciones
- **JavaScript** - Lógica interactiva
- **SweetAlert2** - Alertas bonitas y personalizables
- **Google Fonts** - Tipografía Poppins

## 🎨 Paleta de Colores

El proyecto utiliza una paleta moderna y cálida:
- **Gradiente Principal**: Rosa (#ff758c) → Rosa claro (#ff7eb3)
- **Fondo Glassmorphism**: Blanco translúcido con blur
- **Gift Card**: Dorado (#ffd700 → #ffed4e)
- **Acentos Rojos**: #ff4f81, #c41e3a

## 🚀 Cómo Usar

### Instalación

1. Clona el repositorio:
```bash
git clone https://github.com/usuario/CumplePili.git
cd CumplePili
```

2. Abre en un servidor local (necesario para funcionamiento completo):
```bash
# Con Python 3
python -m http.server 8000

# O con Node.js
npx http-server
```

3. Accede a `http://localhost:8000` en tu navegador

### Personalización

#### Cambiar el código del Nivel 1
En `nivel1.html`, busca:
```javascript
const correcto = "3030"; // 👉 CAMBIAR POR TU CODIGO
```

#### Cambiar el monto de la Gift Card
En `nivel4.html`, busca:
```html
<p class="giftcard-amount">$100.000</p>
```

#### Cambiar el código de la Gift Card
En `nivel4.html`, modifica:
```html
<p class="giftcard-code" id="giftcardCode">GCP-2026-PILI-MAYOR</p>
```

#### Personalizar Mensajes
Todos los mensajes están en etiquetas `<p>` y `<h1>`. Simplemente edítalos directamente en los archivos HTML.

#### Cambiar Colores
Modifica `style.css`:
- Gradiente de fondo en `body`
- Colores de botones en `button`
- Colores de la gift card en `.giftcard`

## 📱 Responsividad

El proyecto es **100% responsivo** y funciona perfectamente en:
- ✅ Escritorio
- ✅ Tablet
- ✅ Móvil

## 🎯 Flujo de la Experiencia

```
Inicio (index.html)
        ↓
   [Comenzar]
        ↓
Nivel 1: Código (nivel1.html)
        ↓
   [Desbloquear]
        ↓
Nivel 2: Desafío (nivel2.html)
        ↓
   [Completar]
        ↓
Nivel 3: Desafío (nivel3.html)
        ↓
   [Completar]
        ↓
Nivel 4: PREMIO MAYOR (nivel4.html)
        ↓
   [Copiar / Compartir]
```

## 💡 Ideas de Desafíos para Personalizar

- Adivinanzas personalizadas
- Preguntas sobre momentos especiales compartidos
- Pruebas de conocimiento sobre la persona
- Desafíos visuales o de lógica
- Mensajes cifrados o códigos
- Trivia personalizada

## 🎁 Personalización Recomendada

Para obtener el máximo impacto, personaliza:

1. **Nombres y Saludos**: Adapta los mensajes al nombre y edad de la persona
2. **Códigos**: Usa fechas significativas, números especiales
3. **Recompensas**: Cambia el monto de la gift card o el tipo de premio
4. **Colores**: Usa los colores favoritos de la persona
5. **Desafíos**: Crea preguntas y pruebas significativas

## 📝 Licencia

Este proyecto es de uso personal. Siéntete libre de adaptarlo para celebraciones especiales.

## 💌 Créditos

Diseñado con ❤️ para hacer cumpleaños inolvidables.

## 🐛 Solución de Problemas

### Las alertas no aparecen
Asegúrate de que SweetAlert2 está cargado desde el CDN en las etiquetas `<head>`.

### Los estilos no se aplican
Verifica que `style.css` está en la misma carpeta y la ruta es correcta.

### El botón compartir no funciona
La API de compartir es compatible con navegadores modernos en dispositivos móviles. En escritorio, muestra un modal alternativo.

## 📞 Contacto y Sugerencias

¿Ideas para mejorar? ¡Abre un issue o fork el proyecto!

---

**Hecho con mucho ❤️ para momentos especiales**
