# Estado

**Rama:** `feature/buscador-agencia` (solo local, sin publicar). Producción (`main`, GitHub Pages) sin cambios.

## Verificado (2026-12-07, Chrome sin interfaz, servidor local)

- Búsqueda por nombre contra las 496 agencias de la base: exactos 496/496, sin tildes 496/496,
  con letras intercambiadas 495/496 (el único fallo queda "Por revisar" con la agencia correcta primero).
  17/17 nombres del desplegable de la tienda (La Libertad) encontrados.
- Excel real del PO (13 pedidos): 8 "Agencia elegida"; "JR AGUILAR" (no existe en Shalom) → "Por revisar"
  con Jr Mayro / Amarilis Co; Loreto y Cajamarca sin dirección → "Por revisar" con agencias de su ciudad principal;
  3 de Lima → "Motorizado", sin enlaces de Shalom/Maps, mensaje con el distrito sin "(ContraEntrega)".
- Formato antiguo (Excel anterior, 11 pedidos): se siguen ubicando por dirección como antes; Lima → "Motorizado".
- Scroll: la pantalla no se mueve sola durante el proceso (posición 0 todo el tiempo).
- Sin errores de JavaScript. Escritorio y celular revisados.
- Sin botón "Corregir": mismos resultados con el Excel real. La conexión con Google Sheets no se volvió a probar tras quitarlo.

- Corregir agencia (hoja simulada con el código real de Apps Script): guardar, cancelar, recargar, hoja cambiada por
  otro, Apps Script anterior y modo Excel. Formato guardado reconocido en 496/496 agencias.

## Pendiente

- El PO debe actualizar Apps Script (pegar el código y publicar versión nueva). Sin probar con la hoja real.

- Prueba del PO en local y aprobación para publicar en `main`.
