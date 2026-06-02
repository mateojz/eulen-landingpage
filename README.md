# Eulen AI — Landing v2

Landing page de **Eulen AI**, la plataforma de IA contable que automatiza el ciclo financiero completo desde la causación de facturas hasta el reporting ejecutivo.

Esta versión presenta la suite de **6 productos** de la plataforma con un carrusel interactivo, donde **Factura de Compra** (el producto estrella) incluye el gráfico de integración DIAN → Eulen AI → ERPs y el proceso de onboarding en 4 pasos embebidos.

## Productos de la plataforma

| #  | Producto              | Descripción                                                                  |
| -- | --------------------- | ---------------------------------------------------------------------------- |
| 01 | Factura de Compra     | Causación inteligente de facturas de compra con IA y parametrización ERP     |
| 02 | Factura de Venta      | Generación automática de facturas electrónicas para sistemas sin facturación |
| 03 | Estados Mercantiles DIAN | Gestión de eventos mercantiles por factura de compra                      |
| 04 | Conciliación Bancaria | Análisis de extractos bancarios con IA, alertas y conexión al ERP            |
| 05 | Smart Audit           | Motor con +15 reglas de auditoría estándar sobre reportes contables          |
| 06 | Finance Reporting     | Reporting financiero con +10 KPIs y análisis narrativo con IA                |

## Stack

- **HTML5 + CSS3 + JS vanilla** (ES6+). Sin frameworks, sin build step.
- **Firebase Hosting** para deploy.
- Diseño responsivo (mobile / tablet / desktop) con paleta morado-azul corporativa.

## Estructura del proyecto

```
eulen-landing-v2/
├── index.html          Página principal (hero, problemas, productos, CTA, footer)
├── styles.css          Todos los estilos (carrusel, mini-flow, mini-steps, animaciones)
├── script.js           Lógica del carrusel + scroll suave + animaciones del hero
├── 404.html
├── assets/
│   └── logos/          Logos de ERPs partners (Oracle, SAP, SIIGO) + utilidades
├── environment.js      Variables de entorno
├── firebase.json       Config de Firebase Hosting
├── .firebaserc         Identificador del proyecto Firebase
└── package.json
```

## Secciones de la landing

1. **Hero** — Título, propuesta de valor y estadísticas (75% tareas eliminadas / +12h ahorradas / 0 errores).
2. **Problemas** — 4 dolores contables clásicos.
3. **Productos** — Grid 3×2 de las 6 cards + **carrusel** detallado debajo:
   - Navegación por **tabs**, **flechas laterales** y **dots**.
   - Soporta **teclado** (flechas ← →) y **swipe** táctil.
   - Slide de **Factura de Compra** incluye el gráfico de integración y el proceso en 4 pasos.
4. **CTA** — Calendly para agendar demo + WhatsApp.
5. **Footer** — Email y WhatsApp de contacto.

## Desarrollo local

No requiere instalación. Sirve los archivos estáticos con cualquier servidor:

```bash
# Opción 1 — Python
cd eulen-landing-v2
python3 -m http.server 8765

# Opción 2 — Node
npx http-server -p 8765

# Opción 3 — VS Code
# Extensión Live Server → click derecho en index.html → "Open with Live Server"
```

Abre `http://localhost:8765/` en el navegador.

## Deploy a Firebase

```bash
# Una sola vez
npm install -g firebase-tools
firebase login

# Cada deploy
firebase deploy --only hosting
```

El `firebase.json` ya está configurado para servir esta carpeta como sitio estático.

## Configuración de contactos

Los enlaces de WhatsApp, Calendly y email están hardcoded en `index.html`. Si cambian, busca y reemplaza:

| Dato      | Valor actual                                    |
| --------- | ----------------------------------------------- |
| Email     | `contacto@eulenai.com`                          |
| WhatsApp  | `+57 311 376 8003` (`wa.me/573113768003`)       |
| Calendly  | `https://calendly.com/mateo-eulenai/30min`      |

## Decisiones de diseño relevantes

- **El carrusel fija la altura del viewport** al alto de la slide más alta (Factura de Compra). Esto evita layout shift cuando el usuario cambia entre slides de distinto contenido, y mantiene el CTA siempre en la misma posición vertical.
- **El header sticky NO se oculta al scrollear hacia abajo** — esa lógica entraba en conflicto con el scroll programático del carrusel. Si se reactiva en el futuro, hay que coordinarla con una bandera tipo `window.__isProgrammaticScroll`.
- **`scroll-padding-top: 100px` en `html`** asegura que cualquier scroll por ancla o `scrollIntoView` respete el espacio del header sticky.

## Browser support

Chrome 90+, Firefox 88+, Safari 14+, Edge 90+.

## Próximas mejoras candidatas

- [ ] Google Analytics 4 / eventos de conversión
- [ ] Mockups visuales para los 5 productos no-estrella
- [ ] Testimonios de clientes reales
- [ ] Soporte multi-idioma (EN)
- [ ] Mejoras de accesibilidad: focus visible en tabs del carrusel
