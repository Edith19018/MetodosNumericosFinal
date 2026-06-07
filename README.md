# SimulaBolivia — Desafío Final Métodos Numéricos

Simulación numérica de abastecimiento, precios y conflicto social en contexto de crisis.

## 📋 Descripción

Página web interactiva que aplica métodos numéricos para modelar y simular problemas reales relacionados con abastecimiento, transporte, precios, reservas y dinámica económica en Bolivia.

## 🧮 Módulos implementados

| Módulo | Escenario | Métodos numéricos |
|--------|-----------|-------------------|
| 01 | A — Optimización del abastecimiento | Jacobi, Gauss-Seidel, SOR, LU, Gradiente Conjugado |
| 02 | E — Umbrales críticos | Bisección, Newton-Raphson, Secante |
| 03 | C — Curva de precios de alimentos | Lagrange, Newton (dif. divididas), Splines cúbicos |
| 04 | D — Costo acumulado y poder adquisitivo | Trapecio, Simpson 1/3, Simpson 3/8 |
| 05 | B — Vaciado de reservas de carburantes | Euler, Heun, Runge-Kutta 4 |

## 🚀 Tecnologías

- HTML5
- CSS3 (custom variables, responsive, animaciones)
- JavaScript (vanilla, sin frameworks)
- Chart.js (visualizaciones)
- Google Fonts (Syne, IBM Plex Mono, Manrope)

## 📁 Estructura del proyecto

```
proyecto-metodos-numericos/
├── index.html      # Página principal con todos los módulos
├── style.css       # Estilos globales y diseño responsivo
├── app.js          # Lógica de todos los métodos numéricos
└── README.md       # Este archivo
```

## 🌐 Publicación en GitHub Pages

### Paso 1 — Crear repositorio
1. Ve a [github.com](https://github.com) e inicia sesión
2. Clic en **New repository**
3. Nombre: `proyecto-metodos-numericos`
4. Marca **Public**
5. Clic en **Create repository**

### Paso 2 — Subir archivos
```bash
git init
git add .
git commit -m "Proyecto Métodos Numéricos — SimulaBolivia"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/proyecto-metodos-numericos.git
git push -u origin main
```

### Paso 3 — Activar GitHub Pages
1. En tu repositorio, ve a **Settings**
2. Sección **Pages** (menú izquierdo)
3. Source: **Deploy from a branch**
4. Branch: `main` / `/ (root)`
5. Clic **Save**
6. En ~2 minutos tu página estará en:
   `https://TU_USUARIO.github.io/proyecto-metodos-numericos/`

## 📝 Formato de entrega

```
Título del proyecto: SimulaBolivia — Simulación numérica de abastecimiento y precios
Enlace de la página web publicada: https://TU_USUARIO.github.io/proyecto-metodos-numericos/
Enlace del repositorio Git: https://github.com/TU_USUARIO/proyecto-metodos-numericos

Datos del integrante:
Nombre completo: [TU NOMBRE]
Escenarios desarrollados: A (Módulo 1), E (Módulo 2), C (Módulo 3), D (Módulo 4), B (Módulo 5)
```

## ✅ Checklist de autoevaluación

- [x] Título claro del proyecto
- [x] Contexto del problema real explicado
- [x] Módulo de sistemas de ecuaciones lineales (5 métodos)
- [x] Módulo de raíces de ecuaciones (3 métodos)
- [x] Módulo de interpolación (3 métodos)
- [x] Módulo de integración numérica (3 métodos)
- [x] Módulo de ecuaciones diferenciales (3 métodos)
- [x] Formularios para ingresar datos
- [x] Resultados en pantalla (no solo consola)
- [x] Tablas y gráficos en cada módulo
- [x] Algoritmo explicado en cada módulo
- [x] Interpretación de resultados
- [x] Diseño responsivo (móvil y escritorio)
- [x] Código separado en HTML, CSS y JavaScript
- [x] Conclusiones del proyecto
- [x] Análisis académico sin posicionamiento político
