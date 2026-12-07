# Decisiones

## 2026-12-07 — Agencia elegida por el cliente (`feature/buscador-agencia`)

- **Tipo de envío por la columna Distrito.** "Envío por AGENCIA" → agencia elegida; "(ContraEntrega)" → motorizado en
  Lima; cualquier otro valor → flujo antiguo (ubicar la dirección del cliente). Así siguen funcionando los pedidos viejos.
- **La agencia se busca por nombre**, no por dirección: el texto antes de la primera coma de la columna Dirección se
  compara con los nombres de la base dentro del mismo departamento (tolerante a tildes, mayúsculas y errores de tipeo).
  Las direcciones del formulario y las de shalom.com.pe no coinciden; la dirección solo desempata.
- **La columna Provincia no se usa para filtrar**: el formulario nuevo repite ahí el departamento.
- **Si el nombre no existe en la base** (p. ej. "JR AGUILAR"): se ubica la dirección escrita dentro del departamento y
  se proponen las agencias más cercanas como "Por revisar". Si tampoco se ubica, se proponen las de nombre parecido o
  las de la capital del departamento. Nunca queda "no encontrada" (decisión del PO).
- **Dirección vacía**: se proponen las agencias de la capital del departamento como "Por revisar".
- **Lima (ContraEntrega o provincia Lima/Callao)**: no se busca agencia ni se muestran "Ver en Maps" / "Ver en Shalom"
  (decisión del PO). Mensajes, WhatsApp y estados siguen igual.
- **Sin salto automático** a la fila que se procesa: el usuario controla el scroll (pedido del PO).
- La columna Referencia ya no se usa en pedidos con agencia elegida.
- **Botón "Corregir" eliminado** (pedido del PO), con su ventana para editar dirección y coordenadas y elegir agencia.
  Se recupera desde git (commit 3dc127f). La agencia elegida no se guarda en la hoja (decisión del PO).
- **Columna "Distancia (km)" eliminada** de la tabla y del Excel descargado (pedido del PO). Se recupera desde git (commit 744cda5).
- **Botón "Corregir" vuelve, solo para cambiar la agencia** (PO), en pedidos con envío por agencia ("Por revisar" y
  "Agencia elegida"). Lista las agencias del departamento, pide confirmación y guarda `NOMBRE, dirección` en la columna
  DIRECCIÓN de la hoja; el valor anterior queda como nota de la celda. Reemplaza la decisión de no guardar en la hoja.
- **Distrito vacío en un pedido de provincia** se trata como envío por agencia ("Por revisar", con botón Corregir).
- Distrito "-" cuenta como vacío; si Departamento está vacío se toma de Provincia (filas antiguas de la hoja).
- **Mensajes:** el de provincia lleva dirección y referencia de la agencia; los pedidos "Por revisar" tienen su propio mensaje con las agencias sugeridas de la misma provincia. Lima no cambia.
