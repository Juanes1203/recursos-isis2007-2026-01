# 🚀 Guía de Deployment - GitHub Pages

## Pasos para hacer el deployment

### 1. Crear el repositorio en GitHub

1. Ve a [GitHub](https://github.com) y crea un nuevo repositorio
2. **Nombre sugerido:** `recursos-isis2007-2026-01` o `isis2007-recursos-2026-01`
3. **NO** inicialices el repositorio con README, .gitignore o licencia
4. Copia la URL del repositorio (ej: `https://github.com/TU-USUARIO/recursos-isis2007-2026-01.git`)

### 2. Conectar el repositorio local con GitHub

Desde el directorio `recursos-2026-01`, ejecuta:

```bash
# Reemplaza TU-USUARIO y NOMBRE-REPOSITORIO con tus valores
git remote add origin https://github.com/TU-USUARIO/NOMBRE-REPOSITORIO.git
git branch -M main
git push -u origin main
```

### 3. Habilitar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings** (Configuración)
3. En el menú lateral, busca **Pages**
4. En **Source** (Fuente):
   - Selecciona **Branch: main**
   - Selecciona **Folder: / (root)**
5. Haz clic en **Save** (Guardar)

### 4. Acceder a tu sitio

Tu sitio estará disponible en:
```
https://TU-USUARIO.github.io/NOMBRE-REPOSITORIO/
```

**Nota:** Puede tomar unos minutos para que el sitio esté disponible después de habilitar GitHub Pages.

## Actualizar el sitio

Cada vez que hagas cambios, simplemente ejecuta:

```bash
git add .
git commit -m "Descripción de los cambios"
git push
```

Los cambios se reflejarán automáticamente en GitHub Pages en unos minutos.

## Estructura del repositorio

```
recursos-2026-01/
├── index.html          # Página principal (sin navegación a otras secciones)
├── Archivos_de_Curso/  # Carpeta con todos los PDFs
│   ├── 1.Canvas + business model.pdf
│   ├── 2.Tips for Ideas.pdf
│   └── ... (11 archivos en total)
├── README.md           # Documentación del repositorio
└── .gitignore          # Archivos ignorados por Git
```

## Características del sitio

✅ Solo muestra recursos (sin enlaces a otras páginas)  
✅ Búsqueda de recursos  
✅ Filtrado por categorías  
✅ Visualización de PDFs en el navegador  
✅ Descarga de archivos  
✅ Diseño responsive  
✅ Interfaz moderna  

## Solución de problemas

### El sitio no carga
- Verifica que GitHub Pages esté habilitado en Settings > Pages
- Asegúrate de que la rama sea `main` y la carpeta sea `/ (root)`
- Espera unos minutos después de habilitar GitHub Pages

### Los PDFs no se cargan
- Verifica que la carpeta `Archivos_de_Curso` esté en el repositorio
- Asegúrate de que todos los archivos PDF estén incluidos en el commit
- Verifica que las rutas en `index.html` sean relativas (sin `/` inicial)

### Cambios no se reflejan
- Espera 1-2 minutos después de hacer push
- Verifica que los cambios estén en la rama `main`
- Limpia la caché del navegador (Ctrl+F5 o Cmd+Shift+R)
