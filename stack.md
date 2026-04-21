# Stack técnico — Kerimet Investment SRL

## Decisión de stack confirmada
- El desarrollo de la landing se hará con **Astro**.
- **Stitch** queda reservado solo para exploración visual/estética y pruebas de diseño.
- No se usará Stitch como frontend en producción.
- La web objetivo es una **single-page landing** para **Kerimet Investment SRL**.

## Stack recomendado (práctico y liviano)

### Núcleo
- **Astro** como framework principal.
- Generación estática con componentes `.astro`.
- SEO y rendimiento optimizados por defecto.

### Capas de soporte
- **HTML/CSS/JS** para estructura, estilos y microinteracciones.
- **TypeScript opcional** para scripts o tipado cuando convenga.
- Librerías mínimas: solo si agregan valor real (p. ej. carrusel, validación o animaciones).

### Estructura sugerida de contenido y assets
- `src/pages/index.astro`: landing completa (1 pantalla).
- `src/components/`: bloques reutilizables (`Header`, `Hero`, `Services`, `Projects`, `CTA`, `Footer`).
- `src/layouts/`: layout base simple.
- `src/styles/`: estilos globales y variables de marca.
- `src/data/` o `src/content/`: texto editable de secciones.
- `public/`: imágenes, íconos, favicon, documentos.

### Opciones de despliegue (placeholder)
- `Vercel`, `Netlify`, `Cloudflare Pages` o host estático equivalente.
- Selección por confirmar según presupuesto, dominio y CI/CD existente.

## Integraciones y pendientes
- **Instagram gallery**: integración pendiente de decidir (fuente API/direct link de feed, caché y fallback si no hay respuesta).

## Decisiones por confirmar
- Proveedor de despliegue final (`por confirmar`).
- Estrategia de dominio y SSL (`por confirmar`).
- Si usar JS mínimo o TS en proyecto (`por confirmar` para alcance inicial).