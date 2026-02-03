# Recursos del Curso - Diseño de Productos e Innovación en TI 2026-01

Este repositorio contiene los recursos y materiales del curso **ISIS2007 - Diseño de Productos e Innovación en Tecnologías de Información** para el semestre **2026-01**.

## 📚 Contenido

Este sitio web proporciona acceso a todos los recursos del curso, incluyendo:
- Canvas y Modelo de Negocio
- Guías de Pitch Decks
- Materiales de UI/UX Design
- Estrategias de Monetización
- Recursos de Financiamiento
- Y más...

## 🚀 Deployment en GitHub Pages

### Opción 1: Usar este repositorio existente

1. **Renombrar el archivo principal:**
   ```bash
   mv recursos-2026-01.html index.html
   ```

2. **Inicializar Git (si no está inicializado):**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Recursos 2026-01"
   ```

3. **Crear repositorio en GitHub y hacer push:**
   ```bash
   git remote add origin https://github.com/TU-USUARIO/NOMBRE-REPOSITORIO.git
   git branch -M main
   git push -u origin main
   ```

4. **Habilitar GitHub Pages:**
   - Ve a Settings > Pages en tu repositorio de GitHub
   - Selecciona la rama `main` como fuente
   - Selecciona la carpeta `/ (root)`
   - Guarda los cambios

### Opción 2: Crear un nuevo repositorio (Recomendado)

1. **Crear un nuevo directorio:**
   ```bash
   mkdir recursos-2026-01
   cd recursos-2026-01
   ```

2. **Copiar archivos necesarios:**
   ```bash
   # Desde el directorio del proyecto original
   cp recursos-2026-01.html index.html
   cp -r Archivos_de_Curso .
   ```

3. **Inicializar Git:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Recursos 2026-01"
   ```

4. **Crear repositorio en GitHub:**
   - Ve a GitHub y crea un nuevo repositorio (ej: `recursos-isis2007-2026-01`)
   - No inicialices con README, .gitignore o licencia

5. **Conectar y hacer push:**
   ```bash
   git remote add origin https://github.com/TU-USUARIO/recursos-isis2007-2026-01.git
   git branch -M main
   git push -u origin main
   ```

6. **Habilitar GitHub Pages:**
   - Ve a Settings > Pages en tu repositorio
   - Selecciona la rama `main` como fuente
   - Selecciona la carpeta `/ (root)`
   - Tu sitio estará disponible en: `https://TU-USUARIO.github.io/recursos-isis2007-2026-01/`

## 📁 Estructura del Repositorio

```
.
├── index.html (o recursos-2026-01.html)
├── Archivos_de_Curso/
│   ├── 1.Canvas + business model.pdf
│   ├── 2.Tips for Ideas.pdf
│   ├── 3.How to pitch your company - Y Combinator.pdf
│   ├── 4.How to design a better pitch deck - Y Combinator.pdf
│   ├── Monetization 2.pdf
│   ├── 6.VC funding vs Bootstrapping.pdf
│   ├── 7.Charla UIUX v2.0.pdf
│   ├── 8.Propiedad intelectual en PMC.pdf
│   ├── 9.RunningLean.pdf
│   ├── 10.Landing page advices.pdf
│   └── 11.Landing page examples.pdf
└── README.md
```

## ✨ Características

- ✅ Búsqueda de recursos
- ✅ Filtrado por categorías
- ✅ Visualización de PDFs en el navegador
- ✅ Descarga de archivos
- ✅ Diseño responsive
- ✅ Interfaz moderna y fácil de usar

## 📝 Notas

- Todos los archivos PDF deben estar en la carpeta `Archivos_de_Curso/`
- El archivo principal debe llamarse `index.html` para GitHub Pages
- Las rutas de los archivos son relativas, funcionan correctamente en GitHub Pages

## 🔗 URL del Sitio

Una vez configurado GitHub Pages, tu sitio estará disponible en:
```
https://juanes1203.github.io/recursos-isis2007-2026-01/
```
