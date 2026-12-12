# Programa de conferencias · Evento de Educación Matemática

Aplicativo web para explorar el programa del evento: filtros por día, horario, sala, temática y autor; vistas por grupo, parrilla y "Mi agenda".

## Conectar la hoja de Google Sheets

1. En la hoja: **Archivo → Compartir → Publicar en la web**, pestaña del programa, formato **CSV**.
2. Copia el enlace y pégalo en `HOJA_CSV`, al comienzo del `<script>` de `index.html`.
3. Columnas: `dia, inicio, fin, sala, tematica, titulo, autores, institucion, resumen, tipo` (autores separados por `;`).

La página revisa la hoja cada minuto (`REVISAR_CADA`). Google tarda unos minutos en publicar cada cambio.

Mientras `HOJA_CSV` esté vacío, se muestra un programa de ejemplo con datos ficticios.
