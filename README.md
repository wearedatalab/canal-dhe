# Canal DHE — Rediseño 2026

Propuesta de rediseño web del portal de **Canal DHE** — *"Más entretenimiento sin cortes"*, un canal de televisión de cine y series.

Sitio estático autónomo (HTML/CSS/JS, sin build) con un enfoque UX/UI de portal premium tipo broadcast/streaming.

## Características

- **Hero cinematográfico** full-bleed con efecto Ken-Burns y franja "Ahora / A continuación" en vivo.
- **Riel de pósters** horizontal con scroll-snap, arrastre y tarjetas que se expanden al pasar el cursor.
- **Guía de programación (EPG)** "Hoy en DHE" con selector de días y detección del programa en emisión según la hora real.
- **Secciones** Movie Hit · Datos Curiosos · Próximamente con modal de tráiler (YouTube).
- **Newsletter**, franja social y footer.
- 100% responsive y accesible (skip link, focus visible, ARIA, `prefers-reduced-motion`).

## Ver en local

```bash
python -m http.server 8788 --directory .
# luego abre http://localhost:8788
```

---

© 2026 DHE Group Inc. · Propuesta de diseño por [Datalab](https://wearedatalab.co).
