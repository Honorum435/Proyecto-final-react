# Charity Landing Page (React + Vite + Tailwind)

Landing page responsive para una iniciativa solidaria. El foco estuvo en traducir con fidelidad un diseño de Figma a componentes reutilizables manteniendo buena performance y limpieza visual.

> Trabajo final del curso Fullstack (UTN). El diseño base fue provisto externamente; la implementación y adaptación a la arquitectura React fue propia.

Presenta secciones de campañas, métricas, equipo y testimonios en un layout adaptable a móviles, tablets y escritorio.

## ✨ Highlights
- Componentización clara (separación de UI y datos simulados)
- Estilos utilitarios con Tailwind para iteración veloz
- Build ultrarrápido gracias a Vite
- Base fácil de escalar (nomenclatura consistente y archivos divididos por responsabilidad)

## 🚀 Demo en producción
Disponible en Vercel: **https://proyecto-final-react-42a2.vercel.app/**

## 📷 Capturas
![Screenshot principal](public/screenshot.png)
<!-- Puedes añadir más capturas si lo deseas colocando archivos adicionales en /public -->

## 🧱 Stack principal
- React 18 (funcional + hooks)
- Vite (dev server / bundling)
- Tailwind CSS + PostCSS
- ESLint para estandarizar código

## 📂 Estructura (alto nivel)
```
src/
  components/   # Componentes reutilizables de UI
  assets/       # (si se agregan assets manejados por bundler)
  ...           # Otros módulos / hooks / utils futuros
public/         # Imágenes estáticas y favicon
```

## ▶️ Ejecución local
1. Clonar el repositorio
2. Instalar dependencias
	```bash
	npm install
	```
3. Ambiente de desarrollo (hot reload)
	```bash
	npm run dev
	```
4. Abrir en el navegador: http://localhost:5173

### Scripts útiles
```bash
npm run dev     # Servidor de desarrollo
npm run build   # Genera artefactos de producción en dist/
npm run preview # Sirve el build para verificación local
```

## 🛣️ Posibles mejoras futuras
- Integrar datos reales vía API / CMS
- Añadir dark mode con toggle persistente
- Tests unitarios (React Testing Library + Vitest)
- Optimización de imágenes (formatos WebP/AVIF)
- Animaciones suaves (Framer Motion)

## 📜 Licencia / Uso
Proyecto educativo. Puedes usarlo como referencia o base para proyectos propios dando crédito al autor original.

## 👨‍💻 Autor
Estanislao Cullen
