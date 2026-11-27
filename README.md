# Cronos · Horarios de empleados

Convierte el archivo de fichajes de un reloj biométrico (`attlog.dat`) en un Excel con:

- **Reporte mensual**: días trabajados, horas trabajadas, normales y extra por empleado.
- **Resumen diario**: entrada, salida, horas y horas extra por día.
- **Fichajes**: todos los registros originales.

Reglas: horas extra = lo que pase de 8 h/día (configurable); los domingos todo cuenta como hora extra.

## Uso

Abre la página, arrastra `attlog.dat` (y opcionalmente `user.dat`) y pulsa **Exportar a Excel**.

Todo se procesa en el navegador: los archivos de fichajes **no se suben a ningún servidor**.

## Publicar en GitHub Pages

Settings → Pages → Deploy from branch → `main` / `(root)`.

## Créditos

Usa [SheetJS](https://sheetjs.com) (Apache-2.0), incluido en `index.html`.

## Horarios y llegadas tarde

En **Empleados y horarios** se carga el horario de cada empleado (hasta dos turnos por día) y la tolerancia. Quedan guardados en el navegador; usa **Descargar copia** para respaldarlos o pasarlos a otra PC (no subas esa copia al repositorio). Las horas se suman por tramos entrada-salida.

En **Días de turno** se marcan en un calendario las fechas de turno de cada empleado; esos días se suman los tramos fijos 13:30–15:00 y 20:30–08:30 (del día siguiente).
