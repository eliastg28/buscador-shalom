# Plan — rama `feature/buscador-agencia`

Objetivo: el formulario de la tienda ahora trae la agencia Shalom que eligió el cliente (en la columna Dirección:
"NOMBRE DE AGENCIA, dirección"). La app debe tomar esa agencia directamente en vez de ubicar la dirección del cliente.

| Fase | Rol | Tarea | Estado |
|---|---|---|---|
| 0 | Tech Lead | PLAN / DECISIONS / STATUS | hecho |
| 1 | Frontend | Quitar el salto automático a la fila que se está procesando | hecho |
| 2 | Frontend | Clasificar cada pedido por la columna Distrito (agencia / ContraEntrega / formato antiguo); reconocer Lima "(Departamento)" | hecho |
| 3 | Backend (lógica) | Buscar la agencia por nombre en el departamento; plan B si no existe | hecho |
| 4 | UI Designer | "Agencia elegida", sin enlaces de Shalom/Maps en Lima, Excel exportado | hecho |
| 5 | QA | Datos reales (local, sin publicar) + hoja simulada; escritorio y celular | hecho |
| 6 | DevOps | Commit en la rama; publicar en `main` solo con aprobación del PO | pendiente de aprobación |
