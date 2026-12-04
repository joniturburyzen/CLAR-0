# CLAR-0

Guardias de otorrinolaringología del HU Donostia: diario, histórico y previsión por día y hora.

---

## Instalar como app en el móvil (pantalla de inicio)

### iOS — Safari
1. Abre la URL en **Safari** (no Chrome ni Firefox).
2. Pulsa el icono compartir (cuadrado con flecha hacia arriba).
3. Toca **"Añadir a pantalla de inicio"** → Añadir.

### Android — Chrome
1. Abre la URL en **Chrome**.
2. Pulsa el menú (tres puntos) → **"Añadir a pantalla de inicio"** (o aparece el banner de instalación automáticamente).

---

## Usar en otro PC

### Opción A — GitHub Pages (recomendado)
Si el repo tiene GitHub Pages activo, la URL ya es HTTPS y funciona directamente.  
Abre la URL en Chrome → icono de instalación (⊕) en la barra de direcciones → Instalar.

### Opción B — servidor local
```bash
git clone https://github.com/joniturburyzen/CLAR-0.git
cd CLAR-0
python -m http.server 8080
```
Abre `http://localhost:8080` en Chrome.  
⚠️ El service worker solo funciona en HTTPS o `localhost` — en LAN usa la Opción A.

---

## Estructura del repo

```
index.html           ← app completa (todo en un fichero, sin dependencias locales)
manifest.webmanifest ← metadatos PWA (nombre, iconos, modo standalone)
sw.js                ← service worker (caché offline)
icon-192.png         ← icono Android
icon-512.jpg         ← icono splash
apple-touch-icon.png ← icono iOS
```
