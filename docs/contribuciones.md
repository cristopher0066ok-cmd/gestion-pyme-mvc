# Tabla de contribuciones

> **Esta tabla refleja la realidad del equipo al 29 de noviembre de 2026.** El repositorio y esta tabla deben permitir identificar el trabajo de cada integrante.
> Para cada persona, pegue la evidencia con `git log --author="<nombre>" --oneline` (o enlace a sus commits/PR) y anote qué archivos
> realmente escribió, revisó o probó.

| Integrante | Rol | Archivos / áreas del rol | Aporte realizado (completar) | Evidencia (commits, PR, capturas) |
|---|---|---|---|---|
| Cristopher Quisilema | 1. Coordinación e integración | `Makefile`, `README.md`, `main.cpp`, estructura `ModeloPYME` por secciones, ramas, tablero, acta, bitácora, integración final | Creó la base común (estructura MVC, `ModeloPYME` por secciones, `Makefile`, `README`), las ramas `dev/<nombre>`, la guía de GitHub y los archivos de tareas por rol. Con ayuda de IA generativa (`docs/anexo_ia.md`) completó el Modelo, la Vista, el Controlador, las pruebas, los datos de demostración y la documentación; compiló, probó y revisó el resultado. Integró todo en `main` y preparó la presentación. | Commits en `main` (`git log --author="Cris10"`): base común y commit a891cb7 «Sistema completo…»; `docs/`; `pruebas/` |
| Mateo Moya | 2. Modelo: productos | `Producto.*`, `ModeloPYME_productos.cpp`, `Validaciones.*`, `pruebas/prueba_productos.cpp` | Rol asignado. El código de esta área fue completado por el coordinador sobre la base común. **[Completar por el integrante: qué revisó, probó o corrigió y qué explicará en la defensa.]** | Sin commits propios en el repositorio al 29-nov-2026. **[Pegar aquí `git log --author=...` cuando suba su aporte a `dev/<nombre>`.]** |
| Martin Manguia | 3. Modelo: clientes y proveedores | `Cliente.*`, `Proveedor.*`, `Pendiente.*`, `ModeloPYME_clientes.cpp`, `ModeloPYME_proveedores.cpp`, `pruebas/prueba_clientes_proveedores.cpp` | Rol asignado. El código de esta área fue completado por el coordinador sobre la base común. **[Completar por el integrante: qué revisó, probó o corrigió y qué explicará en la defensa.]** | Sin commits propios en el repositorio al 29-nov-2026. **[Pegar aquí `git log --author=...` cuando suba su aporte a `dev/<nombre>`.]** |
| Sebastián Manrique | 4. Modelo: ventas | `Venta.*`, `DetalleVenta.*`, `Factura.*`, `Tiempo.hpp`, `ModeloPYME_ventas.cpp`, `pruebas/prueba_ventas.cpp`, diagrama de secuencia | Rol asignado. El código de esta área fue completado por el coordinador sobre la base común. **[Completar por el integrante: qué revisó, probó o corrigió y qué explicará en la defensa.]** | Sin commits propios en el repositorio al 29-nov-2026. **[Pegar aquí `git log --author=...` cuando suba su aporte a `dev/<nombre>`.]** |
| Jhon Viturco | 5. Vista | `src/vista/*`, capturas de ejecución (`docs/evidencias/`) | Rol asignado. El código de esta área fue completado por el coordinador sobre la base común. **[Completar por el integrante: qué revisó, probó o corrigió y qué explicará en la defensa.]** | Sin commits propios en el repositorio al 29-nov-2026. **[Pegar aquí `git log --author=...` cuando suba su aporte a `dev/<nombre>`.]** |
| Luis Rios | 6. Controlador | `src/controlador/*`, diagrama de secuencia, pruebas de navegación | Rol asignado. El código de esta área fue completado por el coordinador sobre la base común. **[Completar por el integrante: qué revisó, probó o corrigió y qué explicará en la defensa.]** | Sin commits propios en el repositorio al 29-nov-2026. **[Pegar aquí `git log --author=...` cuando suba su aporte a `dev/<nombre>`.]** |
| Daniel Limaico | 7. Persistencia y reportes | `RepositorioArchivo.*`, `Reportes.hpp`, `ModeloPYME_persistencia.cpp`, `ModeloPYME_reportes.cpp`, `datos/demo/`, `pruebas/prueba_persistencia.cpp` | Rol asignado. El código de esta área fue completado por el coordinador sobre la base común. **[Completar por el integrante: qué revisó, probó o corrigió y qué explicará en la defensa.]** | Sin commits propios en el repositorio al 29-nov-2026. **[Pegar aquí `git log --author=...` cuando suba su aporte a `dev/<nombre>`.]** |
| Ariel Pérez | 8. Calidad y documentación | `docs/matriz_pruebas.md`, UML, manuales, checklist, Product Owner | Rol asignado. Los documentos de calidad (matriz, manuales, checklist, UML) fueron redactados por el coordinador con IA; Ariel es Product Owner. **[Completar por el integrante: qué revisó, probó o corrigió y qué explicará en la defensa.]** | Sin commits propios en el repositorio al 29-nov-2026. **[Pegar aquí `git log --author=...` cuando suba su aporte a `dev/<nombre>`.]** |

Declaración: el código y la documentación de este paquete se elaboraron con ayuda de una herramienta de IA generativa; ver
`docs/anexo_ia.md`. Cada integrante debe haber leído, compilado y comprendido las partes que presenta en la defensa (`docs/guia_defensa.md`).


Nota: el aporte de cada integrante se completa solo con lo que realmente hizo. La evidencia son sus commits en `dev/<nombre>` o enlaces a sus archivos.

## Coevaluación breve

Escala de 0 a 5 por criterio (5 = conducta consistente y respaldada por evidencias; 3 = generalmente adecuada; 1 = evidencia escasa; 0 = sin evidencia).
Criterios tomados de la rúbrica de habilidades blandas del enunciado (sección 11). Cada evaluador califica solo con lo que pudo observar y escribe un comentario breve y verificable.

### Evaluación del coordinador (Cristopher Quisilema), con fecha 29-nov-2026

| Evaluado | Colaboración y respeto (0-5) | Responsabilidad y cumplimiento (0-5) | Comunicación y documentación (0-5) | Comentario (hecho verificable) |
|---|---|---|---|---|
| Cristopher Quisilema | 5 | 5 | 4 | Creó la base común, las ramas, la guía de GitHub y los archivos de tareas; integró todo en main el 28-nov |
| Mateo Moya | 5 | 5 | 5 | Recibió su archivo de tareas el 21-nov; sin commits en dev/mateo al 29-nov |
| Martin Manguia | 5 | 5 | 3 | Recibió su archivo de tareas el 21-nov; sin commits en dev/martin al 29-nov |
| Sebastián Manrique | 5 | 2 | 2 | Recibió su archivo de tareas el 21-nov; sin commits en dev/sebastian al 29-nov |
| Jhon Viturco | 5 | 2 | 2 | Recibió su archivo de tareas el 21-nov; sin commits en dev/jhon al 29-nov |
| Luis Rios | 5 | 2 | 2 | Recibió su archivo de tareas el 21-nov; sin commits en dev/luis al 29-nov |
| Daniel Limaico | 5 | 2 | 2 | Recibió su archivo de tareas el 21-nov; sin commits en dev/limaico al 29-nov |
| Ariel Pérez | 5 | 4 | 5 | Redactó la documentación de Sprint 1 en Drive y subió las fotos de facturas; sin commits en dev/ariel; decisiones de Product Owner pendientes al 29-nov |

### Evaluaciones de los demás integrantes

Cada integrante puede agregar aquí, o en su rama `dev/<nombre>`, su propia evaluación de los otros siete y su autoevaluación con la misma escala. Si algún integrante no la entrega, el coordinador deja constancia de que se le solicitó el 29-nov-2026 y no respondió.

| Evaluador | Entregó (sí/no) | Dónde está |
|---|---|---|
| Mateo Moya | | |
| Martin Manguia | | |
| Sebastián Manrique | | |
| Jhon Viturco | | |
| Luis Rios | | |
| Daniel Limaico | | |
| Ariel Pérez | | |
