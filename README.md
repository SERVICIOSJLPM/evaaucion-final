# Evaluación Excel Básico — Paquete (index + README)

Este paquete incluye **index.html** y **README.md** generados a partir del HTML original, **sin modificar nada** del código fuente.

## Contenido
- `index.html`: copia exacta del archivo HTML entregado (mismo contenido, solo renombrado).
- `README.md`: este archivo con instrucciones de uso.

## Cómo usar
1. **Abrir localmente**: haga doble clic en `index.html` o ábralo en su navegador.
2. **Subir a hosting/Moodle (como recurso HTML normal)**: cargue ambos archivos a una carpeta y apunte al `index.html`.
   - No requiere compilar ni dependencias; usa CDN (Tailwind y otros) permitidos por la *Content-Security-Policy* del propio documento.
3. **No editar**: si necesita cambios, edite una **copia**. Este `index.html` es una réplica exacta para preservar el funcionamiento.

## Notas técnicas clave
- Incluye **modo oscuro automático** (según preferencias del sistema).
- Barra de progreso, feedback inmediato, y **calificación en escala 1–7**.
- Recursos externos autorizados mediante la meta **Content-Security-Policy (CSP)** ya definida en el `<head>`.

## Estructura del proyecto
```
/
├─ index.html   # archivo principal (sin cambios)
└─ README.md    # instrucciones
```

## Créditos
- Fuente: archivo HTML proporcionado por el usuario.
